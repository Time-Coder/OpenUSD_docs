==================================
USD 中的坐标系提案
==================================

.. include:: rolesAndUtils.rst
.. include:: <isonum.txt>

.. note::
   此提案已实施。本文档仅作为历史参考，可能已过时。有关最新文档，请参阅
   `UsdShadeCoordSysAPI 页面 <api/class_usd_shade_coord_sys_a_p_i.html>`_。

版权所有 |copy| 2019, Pixar Animation Studios, *版本 1.0*

.. contents:: :local:

目的
=======

着色艺术家有时需要在 gprim 的对象空间或世界空间之外的 3D 空间中工作，当他们这样做时，渲染器通常必须在同一空间中执行其着色计算。一个常见且 motivating 的例子是 `投影绘画 <https://www.youtube.com/watch?v=fODto17By7o>`_，它允许纹理（或如视频中，完整材质）应用"通过相机投影"而无需 UV。这些"自定义渲染空间"必须在场景图（:cpp:`UsdStage`）中按名称标识，以便它们可以被发现并使渲染器可用，渲染器允许着色器按名称访问它们。渲染空间的更简单、同样常见的用途是为空间程序纹理（例如大理石）定义稳定的 3D 坐标系，以便对象在动画时不会"游过"纹理；在这种更简单的情况下，我们不投影任何东西，因此除了 3D 参考帧之外的其他相机信息是不需要的。

截至 USD 19.03，我们提供仅 Renderman 的 `作用域坐标系 <api/class_usd_ri_statements_a_p_i.html#a631ac5bee48904231b44abf5688362fe>`_ 实现，非常适合 Ri 规范。本文档的目的是设计更通用的坐标系编码，对任何渲染器或着色系统都有用。

要求
============

着色器中按名称标识坐标系
----------------------------------------------------

这更像是我们必须操作的前提条件，而不是我们为此设计施加的要求。通常在 USD 中，想要"使用"其他对象的对象将使用连接或关系**在**USD 中声明其依赖，以稳健地识别被依赖的对象。除了在对跨引用的对象重命名时提供稳健的识别外，这种显式机制还允许我们识别"加载依赖"，例如，当打开 `masked Stage <api/class_usd_stage.html#ade1d90d759a085022ba76ff910815320>`_ 时，我们可以确保包含请求的图元正确行为所需的任何图元。

作为模型几何描述的一部分，坐标系自然地生活在/定义在模型的几何命名空间中。:usda:`Material`及其组成的着色器通常定义在绑定到 :usda:`Material`的几何体"旁边"的某处，没有着色器声明对几何体的显式依赖的先例：唯一的"跨层次结构"依赖点指向相反方向：几何体*绑定*到 :usda:`Material`，通过 targeting :usda:`Material`图元的关系。UsdShade 对象模型通过规定**材质必须完全封装其着色网络**来强化这种单向依赖性，这意味着 :usda:`Material`内的着色器**不能**拥有 targeting 几何层次结构中 :usda:`Material`外部对象的关系（或连接）。因此，我们需要引入一层间接，着色器 targeting 包含的 :usda:`Material`本身的关系，然后 :usda:`Material` targeting 其着色器所需的坐标系。这对于着色艺术家和工作流程来说将是不熟悉和 awkward 的。此外，一些着色语言（例如 OSL）允许动态计算坐标系和其他"外部依赖"的名称，此类依赖永远无法通过关系或连接捕获。

考虑到这些问题，我们因此规定着色器必须能够基于简单名称引用和检索坐标系，而不是通过场景图指针如连接和关系。例如，这与 `OSL <https://github.com/imageworks/OpenShadingLanguage/blob/release/src/doc/osl-languagespec.pdf>`_ 着色器如何使用 transform() 和 matrix() 内置函数在任意命名的坐标系之间转换点/向量/法线，并按名称获取变换矩阵一致。

坐标系必须有作用域
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

从第一个要求，我们知道着色系统（通过其宿主渲染器）必须能够通过某些名称或标识符引用坐标系。创作使用坐标系的着色器或着色网络的艺术家必须使用该名称。为了唯一标识正确的坐标系，我们有两个选项：

    #. **要求每个坐标系在场景中具有全局唯一名称。**

       这允许任何着色器访问任何参考帧，提供了极大的自由，但要求我们要么使用每个坐标系的完整场景路径**作为其标识符**，这意味着着色艺术家要处理的长且难以阅读的条目，**或者**我们想出某种方案，允许较短的名称，在渲染时程序化评估，利用继承属性创建"更唯一"的名称，如``coordSysName = "${ASSEMBLY}_${COMPONENT}_modelSpace"``；此类方案向管线添加复杂性，以及运行时性能成本。全局唯一命名的坐标系通常也可以在任何源场景图中的任何地方定义。这意味着即使渲染场景的一小部分、命名空间连贯的部分（子树），我们也可能需要在渲染前检查*整个*场景以找到所有需要的坐标系。它还使 masked stages 的使用容易出错，因为我们没有 Usd 级别工具来确定我们已经包含了足够的场景以确保我们拥有所有需要的坐标系。

    #. **规定坐标系始终作用域到其子树，具有正常的继承覆盖语义。**

       在此方法中，坐标系仅对命名空间中在其上定义的图元（或在）下方定义的图元"可见"。这允许坐标系具有简短、描述性的名称，并有效地打包在资产中，这些资产将在场景中任意嵌套级别多次引用/实例化，同时仍提供确定性行为。如果祖先图元和子图元都定义了 :usda:`modelSpace`坐标系，那么将是**子图元**的 :usda:`modelSpace`被子图元的所有后代看到。渲染器（或渲染准备器，如 Hydra）有责任在发射着色器时跟踪命名空间上下文，以确保当着色器按名称引用坐标系时发生正确的映射。

Renderman 规范历史上允许两种类型的坐标系。为简单起见，我们选择仅支持一种，并选择更艺术家友好和 masking/isolate 友好的**作用域坐标系**编码。

每个图元的多个坐标系
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在命名空间中的同一图元处定义多个不同坐标系通常很有用 - "model root"图元是定义模型内图元所需的大部分空间的自然位置。

提议的 API 模式
===================

该模式有两个关注点：

    #. 记录定义坐标系的（可能动画的）参考帧

    #. 命名并将参考帧"绑定"到命名空间的子树。


记录参考帧
------------------------------

因为 3D 参考帧可以完全指定为从场景世界空间到该帧的变换，例如通过 USD :usda:`matrix4d` 值类型，我们可以将参考帧紧凑且简单地表示为我们添加到作用域图元的 :usda:`matrix4d`值属性。这样做的缺点是，许多有趣的参考帧已经由场景中已存在的 :usda:`Xformable` 图元部分或完全定义；因此，我们将 baked down 并复制数据以定义坐标系，当参考帧是动画时，这种复制可能相当大，无论如何都是我们总是需要执行的额外计算步骤。此外，Maya 等应用程序已经将参考帧表示为类图元对象，因此我们需要在导入时"deconvolve"。

因此，我们提议将参考帧表示为完整图元。我们允许 **任何** :usda:`Xformable` 图元用作参考帧的定义。我们不需要任何新模式来定义参考帧；如果场景中的新图元仅用于用作坐标系帧，我们可以简单地创建并填充 :usda:`Xform`图元。这也允许我们为 :usda:`Camera` 图元赋予特殊行为以进行投影，如下所示。

绑定参考帧
---------------------------

因为我们可能希望向已经服务于其他主要目的的图元添加坐标系，如 :usda:`SkelRoot` 图元，显然 **我们想使用** :ref:`glossary:API Schema` **来命名/绑定坐标系**。我们有两种通过 API 模式添加"多个某物"的模式：当我们想要添加的"某物"很简单，实际上是单个属性时，我们使用 `非应用 API 模式 <api/_usd__page__generating_schemas.html#Usd_IsAVsAPISchemas>`_，带有添加自定义、命名空间属性的 API，如 `UsdGeomPrimvarsAPI <api/class_usd_geom_primvars_a_p_i.html#details>`_；当"某物"是相关属性的集合时，我们使用 `多重应用 API 模式 <api/_usd__page__generating_schemas.html#Usd_IsAVsAPISchemas>`_ 的更大型机械，如 `UsdCollectionAPI <api/class_usd_collection_a_p_i.html#details>`_。

由于我们的参考帧由独立图元定义，我们在绑定其后代坐标系的"作用域图元"上需要做的只是通过 **关系** 标识它们。如果定义参考帧的图元的名称适合作为坐标系的名称，那么我们可以有单个、多目标关系用于绑定。然而，我们不想依赖这总是成立的（有时需要添加坐标系的人可能无法设置或更改已经定义它的图元的名称），并且它还施加了我们不能创建具有不同名称但完全相同参考帧的两个坐标系的限制，除非复制场景描述或在新图元上添加组合弧。

我们选择"每个坐标系一个关系"的方法，这使得模式看起来非常像（大大简化的）:cpp:`UsdGeomPrimvarsAPI`：我们为在 **绑定站点** 绑定的每个坐标系提供名称，这成为关系的（命名空间前缀）名称，正是该名称被所有后代图元及其消费者所知。

坐标系的绑定 **沿几何层次结构向下** 继承。我们发现这非常有用，例如，使用投影纹理在上下文中绘制整个集/环境中的所有对象。投影特别有用，因为我们的许多集模型可能没有 UV，坐标系的继承意味着我们可以在"集级别"定义单个投影，由集中的所有模型共享。

CoordSysAPI
-----------

具体来说， **UsdShadeCoordSysAPI** 将提供类似于 `UsdGeomPrimvarsAPI <api/class_usd_geom_primvars_a_p_i.html#details>`_ 的创建和查询 API，除了不处理特定的 :cpp:`UsdGeomPrimvar` 对象外，它简单地处理 :cpp:`UsdRelationship` 对象，带有方便的 API 用于按名称提取名称和参考帧。这些关系的命名空间前缀将是 :usda:`coordSys:`（我们选择它而不是 coordinateSystem 是为了简洁，以及内部 Pixar 约定。剩下的只是定义我们应用坐标系的数学。

USD 示例和分析
=======================

这里是在模型上定义的三个坐标系的示例，带有模型 gprims 的隐含复合变换。

.. code-block:: usda

   #usda 1.0
   (
      upAxis = "Y"
   )
   
   def Xform "World"
   {
       double3 xformOp:translate = (5, 0, 0)
       token[] xformOpOrder = ["xformOp:translate"]
   
       def Material "SetLevelMaterial"
       {
           # 这不是完整的 Material 定义！
           def Shader "PrimvarReader_1"
           {
               uniform token info:id = "PxrPrimvar"
               string inputs:varname = "pref"
               string inputs:coordsys = "instanceSpace"
               string inputs:type = "point"
           }
       }
       def Xform "Model"
       {
           rel coordSys:modelSpace = </World/Model/Geom>
           rel coordSys:instanceSpace = </World/Model>
           rel coordSys:paintSpace = </World/Model/Place3dTexture>
           
           double3 xformOp:translate = (2, 0, 0)
           token[] xformOpOrder = ["xformOp:translate"]
   
           def Camera "Place3dTexture"
           {
               token projection = "orthographic"
               # 可以指定 clippingRange 以确保投影
               # 仅影响前表面
               float2 clippingRange = (1, 35)
               double3 xformOp:translate = (0, -10, 0)
               token[] xformOpOrder = ["xformOp:translate"]
           }
   
           def Xform "Geom"
           {
               def Cube "Box"
               {
                   double3 xformOp:translate = (0, 0, 3)
                   token[] xformOpOrder = ["xformOp:translate"]
                   rel material:binding = </World/SetLevelMaterial>
               }
           }
       }
   }

分析：评估的坐标系
--------------------------------------

上面编码的不同可能坐标系中 gprim **Box** 的聚合变换为：

    * **localToWorld(Box) 是 (7, 0, 3)** 单位的平移，Box 的局部变换与其祖先的变换的串联。

    * **modelSpace(Box) 是 (0, 0, 3)** 单位的平移，因为 :usda:`modelSpace` 已在 :sdfpath:`/World/Model` 绑定，所以从 :sdfpath:`/World/Model` 到 :sdfpath:`/World/Model/Geom` 的坐标系变化抵消了所有继承的变换。这将是定义模型大理石纹理的好选择。

    * **paintSpace(Box) 是 (0, -10, 3)** 单位的平移，因为 *paintSpace* 已在 :sdfpath:`/World/Model` 绑定，所以从 :sdfpath:`/World/Model` 到 :sdfpath:`/World/Model/Place3dTexture` 的坐标系变化将 :usda:`Place3dTexture` 的 Y 平移贡献到结果。

    * **instanceSpace(Box) 是 (2, 0, 3)** 单位的平移。这可能是最有趣的"边缘"情况，其中 coordSys targeting 其自己的绑定图元，这有效地排除了绑定图元祖先的贡献，从而将几何体放置到"模型实例"生活的空间中。

分析：坐标系绑定和消费
---------------------------------------------------

上面的示例还包括 :cpp:`UsdShadeMaterial` 图元的部分定义，Box 几何体绑定到该图元。我们特意将 :usda:`Material` 放置在命名坐标系的定义和绑定*之外*，以说明坐标系与**几何体**绑定和继承，而不是与最终使用它们的着色器的 :usda:`Material`绑定和继承。

示例 :usda:`Material` 包含单个 Renderman 着色节点，`PxrPrimvar <https://rmanwiki.pixar.com/display/REN/PxrPrimvar>`_节点，它是几个内置着色器之一，提供字符串输入*coordsys*，命名内置或自定义坐标系，命名的 primvar（如果是空间*类型*）将转换到该坐标系。该坐标系的**值**将根据为其执行着色器的 gprim 而不同。当为 Box gprim 执行时，它将是上面定义的 Box 的 instanceSpace - 但对于绑定到同一 :usda:`Material`的其他几何体可能不同。

投影、相机和 CoordSysAPI
=====================================

在上面的示例中，:usda:`coordSys:paintSpace` targeting 的图元是 :cpp:`UsdGeomCamera` 图元。投影绘画的投影在 DCC 中最常通过操纵相机建立，因为许多相机属性直观且有用，用于指定如何应用投影，如投影方法、光圈（用于缩放纹理）和剪裁平面（用于确定哪些几何体应接收绘画）。但由于最终，应用投影绘画的工作在着色器中进行，大多数渲染器不给着色器直接访问相机参数，这些"额外"参数通常在执行投影的着色图元（如`PxrProjector <https://rmanwiki.pixar.com/display/REN/PxrProjector>`_）上表达，并且必须从 :usda:`Camera` 图元 *复制* 到封装在 :usda:`Material` 内的着色器。

为了使 USD 投影编码对艺术家尽可能自然和稳健，我们作为对象模型的一部分规定，**当** :bi:`coordSys` **的目标是** :usda:`Camera` **图元时**，Hydra 场景委托将从相机中提取相关的投影相关属性，并使它们作为坐标系 Hd 表示的一部分可用于 Hydra 渲染委托。**如果这在精神上似乎合理，那么定义精确哪些 :usda:`Camera` 属性（以及其他基于 API 模式的 :usda:`Camera` 图元属性，如定义投影之间羽化的属性）将是此提案的尾声。

此行为使渲染委托有责任将这些参数即时映射到其渲染器特定着色节点的相关参数。例如，在此世界中，当艺术家向其着色图添加 PxrProjector 节点时，只要他们已将关联的坐标系建立为 :usda:`Camera`，那么一旦他们将 PxrProjector 上的*coordinateSystem*参数设置为 :usda:`coordSys` 的名称，他们就不再需要为任何相机相关参数提供值：**hdPrman**将从 :cpp:`HdCoordSys` 传播它们到 :cpp:`PxrProjector`。

虽然此"参数传播" *可以* 绑定到特定着色节点，但我们相信它也可以通过 :cpp:`SdrShaderProperty` 定义中的元数据促进，类似于我们已经可以将字符串输入注释为表示**资产路径**，我们可以将字符串输入注释为**coordSys 命名**。然后，渲染委托将尝试对具有一个或多个创作的 coordSys 命名输入的任何节点进行参数传播。

我们已经根据 Hydra 架构陈述了此行为，但它也必须由 USD 的任何非 Hydra 消费者遵守，以使数据对交换有用。
