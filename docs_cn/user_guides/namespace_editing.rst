.. include:: ../rolesAndUtils.rst

.. _namespace_editing:

#################
命名空间编辑
#################

命名空间编辑是一种操作，它删除或更改舞台上**组成**图元或属性的命名空间路径。编辑操作目前包括删除和移动（重命名和/或重新父级）组成的图元或属性。

虽然可以使用 Sdf 或 UsdStage API 执行其中一些操作，但这些 API 只能编辑单个层上的图元或属性。此外，任何 targeting 移动或删除对象的路径都需要手动修复。使用命名空间编辑可以轻松安全地跨 :ref:`LayerStack <usdglossary-layerstack>` 删除或移动图元和属性。命名空间编辑处理从多个层组成的对象的编辑，并自动处理更改 :ref:`EditTargets <usdglossary-edittarget>` 或修复 targeting 已编辑对象的路径。

命名空间还通过根据需要添加 **relocates** 组合弧来提供跨组合弧定义的图元的非破坏性编辑。通过使用 relocates，命名空间编辑通过*不*修改组合弧的源来确保非破坏性编辑。这对于您可能无法直接更改组合弧源的工作流程是必要的（例如，您正在引用由不同部门维护且在其他地方也被引用的资产中的图元）。

作为一个简单示例，如果您有具有各种图元的 :filename:`model.usda`：

.. code-block:: usda

    #usda 1.0 
    (
    )

    def Scope "modelScope" (
    )
    {
        def "model1" (
        )
        {
            custom string department = "department A"
        }
    }

以及 :filename:`main.usda`，它将 :filename:`model.usda` 作为子层，并为 :sdfpath:`/modelScope` 和 :sdfpath:`/modelScope/model1` 提供覆盖：

.. code-block:: usda

    #usda 1.0 
    (
        subLayers = [
            @model.usda@
        ]
    )

    over "modelScope" ()
    {
        over "model1" ()
        {
            custom string department = "department N"
        }
    }

将 :filename:`main.usda` 加载到您的舞台后，如果您想使用 UsdStage API 从组成的舞台中完全删除 :sdfpath:`/modelScope/model1`，您必须删除两次：一次在 :filename:`main.usda` 中，然后在更改 :ref:`EditTargets <usdglossary-edittarget>` 后，再在 :filename:`model.usda` 层中删除：

.. code-block:: python

    stage = Usd.Stage.Open("main.usda")

    # 这只会删除 main.usda 中的 model1，而不是
    # model.usda 层中的 model1
    removeResult = stage.RemovePrim("/modelScope/model1")  

    # 在 RemovePrim() 调用之后，我们的组成舞台中仍然有来自 model.usda 的 /modelScope/model1
    # 并且必须将编辑目标设置为 model.usda 层并再次调用 RemovePrim()

而使用命名空间编辑将在单个编辑操作中正确处理从 :filename:`main.usda` 和 :filename:`model.usda` 中删除图元，为您处理编辑目标更改：

.. code-block:: python

    editor = Usd.NamespaceEditor(stage)
    removeResult = editor.DeletePrimAtPath("/modelScope/model1")
    editor.ApplyEdits()

命名空间编辑处理诸如确保 targeting 已编辑对象和覆盖的路径在重命名或重新父级图元后仍然有效等问题。命名空间编辑尝试修复任何使用重命名或重新父级图元路径的现有组合弧、关系目标、属性连接和覆盖，以使用新路径。

命名空间编辑还将使用 **relocates** 来处理更复杂的编辑场景。Relocates 是另一个组合弧，它将远程 :ref:`LayerStack <usdglossary-layerstack>`（即跨组合弧）中定义的图元路径映射到本地命名空间中的新路径位置。有关命名空间编辑如何使用 relocates 的示例，如果您有 :filename:`refModel.usda`：

.. code-block:: usda

    def "modelA" ()
    {
        def "modelAChild" ()
        {
        }
    }

它在 :filename:`main.usda` 中被引用：

.. code-block:: usda

    def "mainModelA" (
        prepend references = @refModel.usda@</modelA>
    )
    {

您可能希望使用命名空间编辑来移动或重命名 :sdfpath:`/mainModelA/modelAChild`。因为 :sdfpath:`/mainModelA/modelAChild` 是跨引用组合弧组成的，所以不能直接编辑，因此命名空间编辑将使用 relocates 来创建编辑。

.. code-block:: python

    # 将 /mainModelA/modelAChild 重命名为 /mainModelA/renamedChild
    # 命名空间编辑将为此编辑使用 relocates
    removeResult = editor.MovePrimAtPath("/mainModelA/modelAChild", "/mainModelA/renamedChild")
    editor.ApplyEdits()

生成的 :file:`main.usda` 的舞台根层将如下所示：

.. code-block:: usda

    #usda 1.0
    (
        relocates = {
            </mainModelA/modelAChild>: </mainModelA/renamedChild>
        }
    )

    def "mainModelA" (
        prepend references = @refModel.usda@</modelA>
    )
    {
    }

.. note::

    **relocates** 是 USD 的新组合弧，是与命名空间编辑分开功能，可以独立于命名空间编辑使用。有关更多详细信息，请参阅 :ref:`usdglossary-relocates`。

.. _nsedit_using_usdnamespaceeditor:

************************
使用 UsdNamespaceEditor
************************

要使用命名空间编辑，首先为您想要执行编辑操作的舞台创建命名空间编辑器实例：

.. code-block:: python

    stage = Usd.Stage.Open("main.usda")
    editor = Usd.NamespaceEditor(stage)

:usdcpp:`UsdNamespaceEditor` 提供用于删除和移动图元或属性的方法。删除图元和属性的方法可以使用路径或 :usdcpp:`UsdPrim`/:usdcpp:`UsdProperty` 实例。移动图元的方法仅使用路径，但 :usdcpp:`UsdNamespaceEditor` 还提供便利方法，使用 :usdcpp:`UsdPrim` 和 :usdcpp:`UsdProperty` 实例重命名或重新父级图元和属性。

当您调用 :usdcpp:`UsdNamespaceEditor` 编辑操作时，操作路径将被验证（例如，传递给 :code:`MovePrimAtPath()` 的路径被检查以确保它们是有效路径），然后操作被排队（以支持批处理操作，请参阅下面的 :ref:`nsedit_batch_edits`）。要执行单个编辑操作，如下面的示例所示，请在每次操作调用后调用 :code:`ApplyEdits()`。

.. code-block:: python

    # 删除特定路径的图元
    editor.DeletePrimAtPath("/asset/child1")
    editor.ApplyEdits()

    # 删除 UsdProperty
    property = stage.GetPropertyAtPath("/model/charA.customProperty")
    editor.DeleteProperty(property)
    editor.ApplyEdits()

    # 移动图元，可能移动到不同的层。此调用假设
    # "/Materials/Material1" 在组成的舞台中尚不存在
    # 并且 "/Materials" 确实存在
    editor.MovePrimAtPath("/asset/Material1","/Materials/Material1")
    editor.ApplyEdits()

    # 使用 MovePropertyAtPath 重命名属性。此调用假设
    # "/model/charA.deprecatedProperty" 在组成的舞台中尚不存在
    editor.MovePropertyAtPath("/model/charA.extraProperty", "/model/charA.deprecatedProperty")
    editor.ApplyEdits()

如前所述，:usdcpp:`UsdNamespaceEditor` 还提供重命名和重新父级 :usdcpp:`UsdPrims <UsdPrim>` 或 :usdcpp:`UsdProperties <UsdProperty>` 的便利方法。

.. code-block:: python

    # 将"/model/extraChar"重命名为"/model/deprecatedChar"
    renamedPrim = stage.GetPrimAtPath("/model/extraChar")
    editor.RenamePrim(renamedPrim, "deprecatedChar")
    editor.ApplyEdits()

    # 将"/model/deprecatedChar"重新父级到"/deprecated"，
    # 假设"/deprecated"在组成的舞台中存在
    reparentedPrim = stage.GetPrimAtPath("/model/deprecatedChar")
    newParentPrim = stage.GetPrimAtPath("/deprecated")
    editor.ReparentPrim(reparentedPrim, newParentPrim)
    editor.ApplyEdits()

    # 将"/model/charA.oldProperty"重新父级并重命名为
    # "/deprecated/deprecatedChar.deprecatedProperty"，
    # 假设"/deprecated/deprecatedChar"在组成的舞台中存在
    reparentedProp = stage.GetPropertyAtPath("/model/charA.oldProperty")
    newParentPrim = stage.GetPrimAtPath("/deprecated/deprecatedChar")
    editor.ReparentProperty(reparentedProp, newParentPrim, "deprecatedProperty")
    editor.ApplyEdits()

请注意，在重命名或重新父级 :usdcpp:`UsdPrim` 或 :usdcpp:`UsdProperty` 后，操作中使用的 :usdcpp:`UsdPrim` 或 :usdcpp:`UsdProperty` 引用将不再有效，因为路径已更改。

.. _nsedit_setting_editor_options:

设置编辑器选项
======================

创建命名空间编辑器时，您可以选择提供控制编辑器行为的编辑选项。当前选项集为：

* **allowRelocatesAuthoring**：如果为 :code:`True`，命名空间编辑器将在需要时使用 relocates 进行编辑。如果为 :code:`False`，命名空间编辑器将不使用 relocates，并在应用或验证需要 relocates 的编辑时发出错误。默认值为 :code:`True`。

以下示例创建 :code:`noRelocatesEditOptions` 编辑选项，禁用 :code:`noRelocatesEditOptions.allowRelocatesAuthoring`，并使用这些选项为 :code:`stage` 创建命名空间编辑器。

.. code-block:: python

    noRelocatesEditOptions = Usd.NamespaceEditor.EditOptions()
    noRelocatesEditOptions.allowRelocatesAuthoring = False

    # 创建/使用不会使用 relocates 的命名空间编辑器
    noRelocatesEditor = Usd.NamespaceEditor(stage, noRelocatesEditOptions)

.. _nsedit_working_with_relocates:

使用 Relocates
======================

如前所述，命名空间编辑将在必要时使用 **relocates** 进行跨组合弧的编辑操作。命名空间编辑将在适当层的元数据 relocates 列表中添加或更新 relocates。以下示例显示层元数据，其中命名空间编辑操作添加了 relocate，以将 :sdfpath:`/mainModelA/modelAChild` 重命名为 :sdfpath:`/mainModelA/renamedChild`：

.. code-block:: usda

    #usda 1.0
    (
        relocates = {
            </mainModelA/modelAChild>: </mainModelA/renamedChild>
        }
    )

对于需要使用 relocates 的删除操作，命名空间编辑将创建一个 relocates 映射，将图元或属性映射到"deleted"目标：

.. code-block:: python

    # 删除引用的图元，这将添加新的 relocates
    editor.DeletePrimAtPath('/RootPrim/ChildInRef')
    editor.ApplyEdits()

.. code-block:: 

    #usda 1.0
    (
        relocates = {
            </RootPrim/ChildInRef>: </DELETED>
        }
    )
