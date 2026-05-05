.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst

=====================
USD 中的简单着色
=====================

本教程演示如何在 USD 中创建简单的纹理材质并将其绑定到几何体。在其中我们：

* `创建模型资产 <#simpleshadinginusd-makingamodel>`_

* `向模型添加一些简单几何体 <#simpleshadinginusd-makingthemesh>`_

* `创建包含着色数据的材质 <#simpleshadinginusd-makeamaterial>`_

* `向材质添加表面着色器 <#simpleshadinginusd-addausdpreviewsurface>`_

* `向表面添加纹理 <#simpleshadinginusd-addtexturing>`_

我们将场景创建为简单的 :ref:`模型 <glossary:Model>` ，向模型中添加几何体和具有简单着色网络的材质，然后将几何体绑定到材质。

为了充分说明这些概念，我们逐步介绍使用 USD Python API 执行这些步骤的 Python 脚本，并显示生成的文本 :filename:`.usda` 输出。

相关脚本和数据文件位于 USD 发行版中的 :filename:`USD/extras/usd/tutorials/simpleShading` 。该目录中的 :filename:`generate_simpleShading.py` 将下面教程步骤中的所有脚本示例捕获到一个脚本中，可以运行它以生成 :filename:`simpleShading.usda` 的最终版本。为方便起见，还提供了遵循所有教程步骤后将生成的 `simpleShading.usda <https://github.com/PixarAnimationStudios/OpenUSD/tree/release/extras/usd/tutorials/simpleShading/simpleShading.usda>`__ 的预生成版本。

创建模型
==============

我们要做的第一件事是创建一个"容器"，它将容纳我们将创建的几何体和着色图元。我们本可以在场景的根作用域中创建 Mesh 和 Material 图元，但通过将它们都放在一个共同的"模型图元"下，我们可以将此资产作为一个整体引用到其他场景中。在 Python shell 中，执行以下操作：

.. code-block:: python

   from pxr import Gf, Kind, Sdf, Usd, UsdGeom, UsdShade
   
   stage = Usd.Stage.CreateNew("simpleShading.usda")
   UsdGeom.SetStageUpAxis(stage, UsdGeom.Tokens.y)
   
   modelRoot = UsdGeom.Xform.Define(stage, "/TexModel")
   Usd.ModelAPI(modelRoot).SetKind(Kind.Tokens.component)

添加网格"Billboard"
=========================

为了简单和简洁，我们坚持使用非常简单的几何体，一个四边形"billboard"，带有 *st* 纹理坐标，将四边形的角映射到 uv 纹理空间中的单位正方形。请注意，我们没有为我们的 Mesh 创建任何法线；这是因为默认情况下网格使用 catmull-clark 细分（要更改细分方案，请使用 :usdcpp:`UsdGeom.Mesh.CreateSubdivisionSchemeAttr() <UsdGeomMesh::CreateSubdivisionSchemeAttr>` ），它为渲染器提供分析计算的法线。

.. code-block:: python

   billboard = UsdGeom.Mesh.Define(stage, "/TexModel/card")
   billboard.CreatePointsAttr([(-430, -145, 0), (430, -145, 0), (430, 145, 0), (-430, 145, 0)])
   billboard.CreateFaceVertexCountsAttr([4])
   billboard.CreateFaceVertexIndicesAttr([0,1,2,3])
   billboard.CreateExtentAttr([(-430, -145, 0), (430, 145, 0)])
   texCoords = UsdGeom.PrimvarsAPI(billboard).CreatePrimvar("st", 
                                       Sdf.ValueTypeNames.TexCoord2fArray, 
                                       UsdGeom.Tokens.varying)
   texCoords.Set([(0, 0), (1, 0), (1,1), (0, 1)])
   
   
   stage.Save()

让我们看看我们目前有什么。上面的最后一步将舞台的当前状态保存到 simpleShading.usd 中（USD 文件可以多次编辑和保存）。在另一个命令 shell 中，尝试：

.. code-block:: sh

   > usdview simpleShading.usda

我们应该看到类似这样的内容：

.. image:: http://openusd.org/images/tut_simple_shading_1.png

创建材质
===============

在 USD 中，我们将几何体**绑定到材质图元**以自定义几何体的着色方式。材质是着色图元网络的*容器*；材质可以包含一个定义*表面*光照响应的网络，以及另一个定义表面*置换*的网络。它还可以为不共享公共着色语言的不同渲染器包含不同的网络。复杂模型将定义多个材质，将不同的几何体（ `Gprims <glossary.html#usdglossary-gprim>`_ ）绑定到不同的材质。

在我们的模型中，我们只有一个 gprim，因此只需要一个材质——让我们创建它！

.. code-block:: python

   material = UsdShade.Material.Define(stage, '/TexModel/boardMat')

添加 UsdPreviewSurface
=======================

我们材质中最重要的着色器是"表面"着色器。我们将其（以及网络中的任何其他着色器）创建为*材质*图元的子项——这就是材质作为着色网络**容器**的含义，这是一个需要保留的重要属性。我们设置表面的*metallic* 和 *roughness* 属性以熟悉设置着色器输入属性。我们未设置值的任何输入都将由渲染器使用 :doc:`着色器规范 <spec_usdpreviewsurface>` 中定义的后备值填充。创建着色器后，我们将材质的*surface* 输出连接到 :cpp:`UsdPreviewSurface` 的*surface* 输出——这标识了材质表面着色的来源。

.. code-block:: python

   pbrShader = UsdShade.Shader.Define(stage, '/TexModel/boardMat/PBRShader')
   pbrShader.CreateIdAttr("UsdPreviewSurface")
   pbrShader.CreateInput("roughness", Sdf.ValueTypeNames.Float).Set(0.4)
   pbrShader.CreateInput("metallic", Sdf.ValueTypeNames.Float).Set(0.0)
   
   material.CreateSurfaceOutput().ConnectToSource(pbrShader.ConnectableAPI(), "surface")

添加纹理
=============

最后一步是添加纹理作为表面*diffuseColor* 的来源。纹理需要在着色网络中使用两个节点：一个 UsdUVTexture 节点来读取和映射纹理，以及一个 UsdPrimvarReader（更准确地说，是 UsdPrimvarReader_float2，读取 float2Array 值:ref:`图元变量 <glossary:Primvar>` 的实现）从绑定到材质的每个几何体部分获取纹理坐标，以告知纹理节点如何将表面坐标映射到纹理坐标。

.. code-block:: python

   stReader = UsdShade.Shader.Define(stage, '/TexModel/boardMat/stReader')
   stReader.CreateIdAttr('UsdPrimvarReader_float2')
   
   diffuseTextureSampler = UsdShade.Shader.Define(stage,'/TexModel/boardMat/diffuseTexture')
   diffuseTextureSampler.CreateIdAttr('UsdUVTexture')
   diffuseTextureSampler.CreateInput('file', Sdf.ValueTypeNames.Asset).Set("USDLogoLrg.png")
   diffuseTextureSampler.CreateInput("st", Sdf.ValueTypeNames.Float2).ConnectToSource(stReader.ConnectableAPI(), 'result')
   diffuseTextureSampler.CreateOutput('rgb', Sdf.ValueTypeNames.Float3)
   pbrShader.CreateInput("diffuseColor", Sdf.ValueTypeNames.Color3f).ConnectToSource(diffuseTextureSampler.ConnectableAPI(), 'rgb')

请注意，我们尚未指定 PrimvarReader 应该读取什么纹理坐标（图元变量）。我们可以直接在它的*varname* 输入上创作图元变量的名称。然而，我们改为演示如何将着色器输入连接到材质上的"公共接口属性"。着色网络中的任何输入都可以连接到其封闭材质的输入，渲染器将在渲染和着色开始**之前**将材质输入的创作值（如果有）迁移到连接到它的任何着色器输入。实际上，这为我们提供了一种"暴露"着色网络深处输入的方法，以便材质的消费者轻松覆盖，因为材质上的所有输入都将公开且可编辑，无需查看材质内部，其中可能包含许多着色图元。

.. code-block:: python

   stInput = material.CreateInput('frame:stPrimvarName', Sdf.ValueTypeNames.Token)
   stInput.Set('st')
   
   stReader.CreateInput('varname',Sdf.ValueTypeNames.Token).ConnectToSource(stInput)

最后，在 billboard 图元上应用 MaterialBindingAPI，将 Mesh 绑定到我们的材质并保存结果！

.. code-block:: python

   billboard.GetPrim().ApplyAPI(UsdShade.MaterialBindingAPI)
   UsdShade.MaterialBindingAPI(billboard).Bind(material)
   
   stage.Save()

在 usdview 中，我们现在应该看到类似这样的内容：

.. image:: http://openusd.org/images/tut_simple_shading_2.png

