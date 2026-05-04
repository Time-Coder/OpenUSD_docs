.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst             

==================
创作变体
==================

本教程逐步介绍如何在 :doc:`tut_inspect_and_author_props` 的 HelloWorld 层上创作变体集。我们从层 :filename:`USD/extras/usd/tutorials/authoringVariants/HelloWorld.usda` 和同一目录中的 Python 代码 :filename:`authorVariants.py` 开始。请将这些文件复制到工作目录并使其可写。

#. 打开舞台并清除 :usda:`Sphere` 的已创作 :usda:`displayColor` 意见。在 USD 中，*本地*意见比*变体*意见更强。因此，如果我们不清除这个意见，它将胜过我们在下面变体中创作的意见。

   要查看实际操作，请注释掉 :python:`Clear()` 并运行教程。下面的步骤仍然创作相同的变体意见，但组合结果显示本地创作的蓝色。那个更强的本地意见覆盖了来自变体的意见。

   有关 USD 中强度顺序的更多详细信息，请参阅 :ref:`usdglossary-livrpsstrengthordering`。

   .. code-block:: python

      from pxr import Usd, UsdGeom
      stage = Usd.Stage.Open('HelloWorld.usda')
      colorAttr = UsdGeom.Gprim.Get(stage, '/hello/world').GetDisplayColorAttr()
      colorAttr.Clear()
      print(stage.GetRootLayer().ExportToString())

   :usda:`</hello/world>` 图元是一个 :usda:`Sphere`；是 :usda:`Gprim` 的模式子类。因此我们可以使用 :python:`UsdGeom.Gprim` API 来处理它。在 USD 中，:usda:`Gprim` 定义了 :usda:`displayColor`，因此所有 gprim 子类都有它。

   .. code-block:: usd
      :emphasize-lines: 14

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello"
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor
              double radius = 2
          }
      }

   生成的场景描述仍然有 displayColor 属性的声明；未来对 :python:`Usd.Attribute` API 的迭代可能会清理这个问题。

#. 在根图元上创建一个名为 :usda:`shadingVariant` 的着色变体

   .. code-block:: python

      rootPrim = stage.GetPrimAtPath('/hello')
      vset = rootPrim.GetVariantSets().AddVariantSet('shadingVariant')
      print(stage.GetRootLayer().ExportToString())

   生成

   .. code-block:: usd
      :emphasize-lines: 7

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello" (
          prepend variantSets = "shadingVariant"
      )
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor
              double radius = 2
          }
      }

#. 在 'shadingVariant' 中创建变体以包含我们将创作的意见。

   .. code-block:: python

      vset.AddVariant('red')
      vset.AddVariant('blue')
      vset.AddVariant('green')
      print(stage.GetRootLayer().ExportToString())

   生成

   .. code-block:: usd
      :emphasize-lines: 20-29

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello" (
          prepend variantSets = "shadingVariant"
      )
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor
              double radius = 2
          }

          variantSet "shadingVariant" = {
              "blue" {
              }

              "green" {
              }

              "red" {
              }
          }
      }

#. 在 :usda:`red` 变体中为球体图元 :usda:`</hello/world>` 创作红色。

   要在 :usda:`red` 变体内部创作意见，我们首先选择变体，然后使用 :python:`Usd.EditContext`。这将编辑定向到变体中。
   
   .. code-block:: python

      vset.SetVariantSelection('red')
      with vset.GetVariantEditContext():
          colorAttr.Set([(1,0,0)])

      print(stage.GetRootLayer().ExportToString())

   如果我们只是调用 :python:`colorAttr.Set()` 而不使用变体编辑上下文，我们将写入一个*本地*意见；具体来说，就是我们在开始时清除的相同意见。
   
   .. code-block:: usd
      :emphasize-lines: 7-9, 30-35

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello" (
          variants = {
              string shadingVariant = "red"
          }
          prepend variantSets = "shadingVariant"
      )
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor
              double radius = 2
          }

          variantSet "shadingVariant" = {
              "blue" {
              }

              "green" {
              }

              "red" {
                  over "world"
                  {
                      color3f[] primvars:displayColor = [(1, 0, 0)]
                  }
              }
          }
      }

   现在 :usda:`hello` 有一个 :usda:`shadingVariant`，默认变体选择为 :usda:`red`，并且 :usda:`red` 变体有一个 :usda:`displayColor` 的意见。

#. 类似地创作蓝色和绿色变体。

   .. code-block:: python

      vset.SetVariantSelection('blue')
      with vset.GetVariantEditContext():
          colorAttr.Set([(0,0,1)])

      vset.SetVariantSelection('green')
      with vset.GetVariantEditContext():
          colorAttr.Set([(0,1,0)])

      print(stage.GetRootLayer().ExportToString())

   生成

   .. code-block:: usd 
      :emphasize-lines: 24-36

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello" (
          variants = {
              string shadingVariant = "green"
          }
          prepend variantSets = "shadingVariant"
      )
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor
              double radius = 2
          }

          variantSet "shadingVariant" = {
              "blue" {
                  over "world"
                  {
                      color3f[] primvars:displayColor = [(0, 0, 1)]
                  }
              }

              "green" {
                  over "world"
                  {
                      color3f[] primvars:displayColor = [(0, 1, 0)]
                  }
              }

              "red" {
                  over "world"
                  {
                      color3f[] primvars:displayColor = [(1, 0, 0)]
                  }
              }
          }
      }

   正如开头提到的，首先 :code:`Clear()` :usda:`primvars:displayColor` 的*本地*意见很重要，因为**本地意见最强**。如果我们没有清除本地意见，出于这个原因，无论选择哪个 :usda:`shadingVariant`，球体都将保持蓝色。

   .. admonition:: 意见强度顺序

      :ref:`强度顺序 <usdglossary-livrpsstrengthordering>` 是 USD 的基本部分。

#. 检查组合结果。

   .. code-block:: python

      print(stage.ExportToString(addSourceFileComment=False))

   显示

   .. code-block:: usd

      #usda 1.0
      (
          defaultPrim = "hello"
      )

      def Xform "hello"
      {
          custom double3 xformOp:translate = (4, 5, 6)
          uniform token[] xformOpOrder = ["xformOp:translate"]

          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor = [(0, 1, 0)]
              double radius = 2
          }

      }
      
   变体发生了什么？:usdcpp:`导出 UsdStage <UsdStage::Export>` 会写入完全评估所有组合运算符（如变体）的组合场景描述。我们称这为 :ref:`扁平化 <glossary:Flatten>`。:ref:`扁平化 <glossary:Flatten>` 组合会应用当前选择的变体中的意见，因此由于最后一次调用 :usdcpp:`SetVariantSelection() <UsdVariantSet::SetVariantSelection>`，我们只得到绿色。

#. 将编辑后的创作层保存到新文件 :filename:`HelloWorldWithVariants.usda`

   与导出 :usdcpp:`UsdStage` 相反，:usdcpp:`导出单个层 <SdfLayer::Export>` 会将其内容原样写入不同的文件。没有扁平化。

   .. code-block:: python

      stage.GetRootLayer().Export('HelloWorldWithVariants.usda')

   我们也可以调用 :code:`Save()` 来用新内容更新原始文件。

#. 在 :filename:`HelloWorldWithVariants.usda` 上运行 :ref:`toolset:usdview`。

   .. image:: http://openusd.org/images/tut_authoring_variants_helloworld1.png

   单击左侧树视图中的 :usda:`hello` 图元。然后单击右下角的 :guilabel:`元数据` 选项卡。您将看到已创作的变体集，其中有一个组合框可以在红色、蓝色和绿色之间切换变体选择。

   .. image:: http://openusd.org/images/tut_authoring_variants_helloworld2.png
                
#. 在解释器中，您可以看到 usdview 创作到 :ref:`会话层 <usdglossary-sessionlayer>` 的变体选择。这与将此层引用到另一层并在引用层中创作变体选择时将看到的稀疏覆盖相同。

   .. code-block:: python

      print(usdviewApi.stage.GetSessionLayer().ExportToString())

   显示

   .. code-block:: python

      #usda 1.0

      over "hello" (
          variants = {
              string shadingVariant = "red"
          }
      )
      {
      }
