.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst

==================
引用层
==================

本教程逐步介绍如何将我们在前几个教程中创建的舞台引用到新舞台中。我们将用作起点的 :filename:`HelloWorld.usda` 和本练习的所有代码都在 :filename:`extras/usd/tutorials/referencingLayers` 文件夹中。

#. 在您想要引用的层上创作 :usda:`defaultPrim` 元数据。这是将被引用的根图元的名称。如果此处未创作，则引用客户端必须指定它想要从引用层获取的根图元路径。我们还希望在默认根图元上创作一个变换，以便稍后覆盖它；为此，我们使用 :usdcpp:`UsdGeomXformCommonAPI 模式 <UsdGeomXformCommonAPI>` ，我们将在后面进一步讨论。

   将 :filename:`extras/usd/tutorials/referencingLayers/HelloWorld.usda` 复制到您选择的文件夹。在该文件夹中，创建并运行具有以下代码的新 Python 脚本：

   .. code-block:: python

      from pxr import Usd, UsdGeom
      stage = Usd.Stage.Open('HelloWorld.usda')
      hello = stage.GetPrimAtPath('/hello')
      stage.SetDefaultPrim(hello)
      UsdGeom.XformCommonAPI(hello).SetTranslate((4, 5, 6))
      print(stage.GetRootLayer().ExportToString())
      stage.GetRootLayer().Save()

   这应该修改您复制的 :filename:`HelloWorld.usda` 使其如下所示：

   .. code-block:: usda

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello"
      {
          double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor = [(0, 0, 1)]
              double radius = 2
          }
      }

#. 现在让我们创建一个新舞台以引用 HelloWorld.usda，并创建一个覆盖图元来包含引用。在您的 Python 脚本中添加以下代码并运行脚本。

   .. code-block:: python

      refStage = Usd.Stage.CreateNew('RefExample.usda')
      refSphere = refStage.OverridePrim('/refSphere')
      print(refStage.GetRootLayer().ExportToString())

   这将输出：

   .. code-block:: usda

      #usda 1.0

      over "refSphere"
      {
      }

   我们之前创建的所有图元都是 :usda:`defs` ，它们是出现在标准场景图遍历中的具体图元（即由执行成像或将舞台导入其他 DCC 应用程序的客户端）。相比之下，:usda:`over` 可以被视为包含一组*推测性意见*，这些意见应用于组合舞台中相应命名空间位置的其他层中可能定义的任何具体图元。Overs 可以包含任何特性、元数据或图元组合运算符的意见。例如，over 可以非破坏性地为上面的 transform 和 displayColor 属性表达不同的意见。

#. 让我们从 HelloWorld 引用舞台。更新您的脚本以添加对 "refSphere" 的引用：

   .. code-block:: python

      refSphere.GetReferences().AddReference('./HelloWorld.usda')
      print(refStage.GetRootLayer().ExportToString())
      refStage.GetRootLayer().Save()

   这将产生（在 :filename:`RefExample.usda` 中）：

   .. code-block:: usda

      #usda 1.0

      over "refSphere" (
          prepend references = @./HelloWorld.usda@
      )
      {
      }

   .. admonition:: 资产路径解析器和文件格式插件

      在此示例中，我们使用文件名来引用层。在实践中，传递给 :python:`Usd.References.AddReference()` 的层标识符可以是路径解析器插件可以解析且场景描述文件格式插件将处理以填充实际场景描述的任何字符串。USD 支持用户可实现的资产路径解析器和文件格式插件，以允许特定站点的自定义和管线集成。USD 不要求层是磁盘上的文件。有关资产解析器的更多信息，请参阅 `Ar 库文档 <api/ar_page_front.html>`__ ，有关文件格式插件的示例，请参阅 :filename:`USD/extras/usd/examples/usdObj/` 中的代码。

   请注意，由于我们在步骤 1 中在 :filename:`HelloWorld.usda` 中创作了 :usda:`defaultPrim` ，我们只需要指定我们要引用的根层，并且推断我们将把 rooted at :sdfpath:`/hello` 的场景图内容带入我们的 :sdfpath:`/refSphere` 。

   在导出的 :filename:`RefExample.usda` 上运行 :program:`usdview` 显示组合结果。

   .. image:: http://openusd.org/images/tut_referencing_layers_refexample.png

   如果在命名空间浏览器中未选择它，usdview 将以橙色显示 :sdfpath:`/refSphere` 以指示它是舞台上的引用点。然而，我们的屏幕截图显示了选定的 refSphere 行，以显示我们的覆盖变换作为属性的外观，并注意在 **Meta Data** 检查器中列出了引用及其目标。还要注意，没有名为 "hello" 的图元，因为它已被引用到 :sdfpath:`/refSphere` 中。
   
#. 让我们将 :usda:`over` 上的变换重置为单位矩阵。将以下内容添加到您的脚本中：

   .. code-block:: python

      refXform = UsdGeom.Xformable(refSphere)
      refXform.SetXformOpOrder([])
      print(refStage.GetRootLayer().ExportToString())

   这应该输出：

   .. code-block:: usda

      #usda 1.0

      over "refSphere" (
          prepend references = @./HelloWorld.usda@
      )
      {
          uniform token[] xformOpOrder = []
      }

   刚才发生了什么？

   `UsdGeomXformable <api/class_usd_geom_xformable.html#details>`_ 模式是基于组件的，允许您指定单个 4x4 矩阵，或无限序列的 translate、rotate、scale、matrix 和（四元数）orientation "ops"。每个 xformable 图元都有一个内置的 :usda:`xformOpOrder` 属性，用于指定应用 ops 的顺序。通过显式地将顺序设置为空列表，如：

   :python:`refXform.SetXformOpOrder([])`
   
   我们告诉模式忽略任何 ops，即使已创作，有效地将变换设置为单位矩阵。我们也可以显式地创作单位矩阵，或将所有现有的、组合的 op 属性设置为其单位值。有关 :code:`Xformable` 和 :code:`XformOps` 的完整解释，请参阅 `UsdGeomXformable 的 API 文档 <api/class_usd_geom_xformable.html#details>`_

#. 更新您的脚本以添加额外的 HelloWorld 引用。

   .. code-block:: python

      refSphere2 = refStage.OverridePrim('/refSphere2')
      refSphere2.GetReferences().AddReference('./HelloWorld.usda')
      print(refStage.GetRootLayer().ExportToString())
      refStage.GetRootLayer().Save()

   更新的 :filename:`RefExample.usda` 应如下所示：

   .. code-block:: usda

      #usda 1.0

      over "refSphere" (
          prepend references = @./HelloWorld.usda@
      )
      {
          uniform token[] xformOpOrder = []
      }

      over "refSphere2" (
          prepend references = @./HelloWorld.usda@
      )
      {
      }

   .. image:: http://openusd.org/images/tut_referencing_layers_xform.png

   我们可以看到我们的 :usda:`over` 已应用于将第一个球体移动到原点，而第二个球体仍然平移了 :code:`(4, 5, 6)` 。

#. 当然，也可以为引用下方的实际球体图元创作 :usda:`overs` 。让我们将第二个球体着色为红色。

   .. code-block:: python

      overSphere = UsdGeom.Sphere.Get(refStage, '/refSphere2/world')
      overSphere.GetDisplayColorAttr().Set( [(1, 0, 0)] )
      print(refStage.GetRootLayer().ExportToString())
      refStage.GetRootLayer().Save()

   请注意，我们不需要再次调用 OverridePrim，因为 :usda:`/refSphere2/world` 已经在组合场景图中存在。如果当前创作层中该图元尚不存在，USD 会在调用 :python:`Usd.Attribute.Set()` 时自动创建 :usda:`over` 。

   :filename:`RefExample.usda` 现在应如下所示：

   .. code-block:: usda

      #usda 1.0

      over "refSphere" (
          prepend references = @./HelloWorld.usda@
      )
      {
          uniform token[] xformOpOrder = []
      }

      over "refSphere2" (
          prepend references = @./HelloWorld.usda@
      )
      {
          over "world"
          {
              color3f[] primvars:displayColor = [(1, 0, 0)]
          }
      }

   .. image:: http://openusd.org/images/tut_referencing_layers_color.png

#. 我们还可以展平组合结果。上面的所有场景描述列表都是舞台的根层，我们在其中执行了创作。在 :usdcpp:`UsdStage` 本身上调用 :usdcpp:`ExportToString() <UsdStage::ExportToString>` 或 :usdcpp:`Export() <UsdStage::Export>` ，将分别打印或保存展平的场景描述。
   
   flattening
      术语*flattening*通常意味着生成单个场景描述层，其中包含来自一组组合层的最终"组合数据"，**且不保留任何组合运算符**，如引用、负载、继承、变体、子层和激活（除了为保留 :ref:`场景图实例化 <glossary:Instancing>` 而生成的引用）。:usdcpp:`UsdStage::Flatten` 展平整个舞台，并由 :code:`Export()` 和 :code:`ExportToString()` 使用。USD 还支持展平单个 :ref:`层栈 <glossary:LayerStack>` 。请参阅 :usdcpp:`UsdFlattenLayerStack` 。

   .. code-block:: python

      print(refStage.ExportToString())

   您的脚本应输出以下展平的舞台字符串。请注意，如果您已在 :program:`usdview` 中打开 :filename:`RefExample.usda` ，您只需在 usdview 的解释器窗口中输入 :code:`print(usdviewApi.stage.ExportToString())` 即可获得相同的展平舞台字符串。

   .. code-block:: usda
                       
      #usda 1.0
      (
          doc = """Generated from Composed Stage of root layer RefExample.usda
      """
      )

      def Xform "refSphere"
      {
          double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = []

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor = [(0, 0, 1)]
              double radius = 2
          }
      }

      def Xform "refSphere2"
      {
          double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor = [(1, 0, 0)]
              double radius = 2
          }
      }

       


