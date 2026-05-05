===============================
UsdPreviewSurface 规范
===============================

.. include:: rolesAndUtils.rst
.. include:: <isonum.txt>

版权所有 |copy| 2019, Pixar Animation Studios, *版本 2.5*

.. contents:: :local:

目标
====

本提案的目标是拥有一个具有基本节点集的预览材质，可用于在电影和游戏管线中从一个平台到另一个平台交换资产，并由随 USD/Hydra 一起发布的生产渲染器原生支持。实际的预演表面旨在为大多数情况提供解决方案，并在多个环境中移动资产，该表面可以与金属和镜面工作流一起使用。

您会注意到我们省略了 subsurface、各向异性镜面高光、布料着色器等概念。对于这些情况，我们建议创建更特定的表面。我们的评估是，行业正在朝着更灵活、非 ubersurface 的表面描述风格发展，正如 `NVIDIA 的 MDL <https://www.nvidia.com/en-us/design-visualization/technologies/material-definition-language/>`_ 所暗示的那样，但行业范围的采用，特别是对于实时游戏引擎，还有一段路要走。我们很高兴 USD/UsdShade 能够支持此类努力（并且 UsdShade 应该已经完全能够表示这样的着色网络）。但我们本提案的目标是从 2018 年开始促进行业内的交换，因此这个第一版本的预览表面是一个更受约束的 ubersurface，反映了 2018 年左右可交换的内容。

我们的起始要求：

    * 我们没有设计像 `Alembic Preview Material <https://github.com/alembic/alembic/wiki/Alembic-Preview-Material-Specification>`_ 那样的单个节点，而是希望设计一个对 UsdShade 中的网络着色友好的预览表面，以便对于可以支持它的客户端，表面的任何信号输入都可以由模式网络驱动。这引导我们设计了一个"最小完整"的四个节点套件，以允许 primvar 和纹理驱动的表面输入。

    ..

    * 我们希望确保我们的设计将促进离线/实时渲染器和内容创作工具之间的可靠交换。我们检查了许多其他规范，我们相信预览表面可以 reasonably well 匹配。

    ..

    * 虽然游戏行业的许多部分依赖*金属工作流*，但许多包也支持更具表现力的*镜面工作流*；鉴于上述几个应用程序以一种或另一种形式支持两者，并且因为我们希望内部使用此预览表面并将镜面工作流用于我们的预览着色，我们设计了一个支持两种工作流的表面。

核心节点 
==========

预览表面
###############

:usda:`UsdPreviewSurface` 旨在模拟一种"现代"物理基础表面，在表现力和当今 DCC、游戏引擎和其他实时渲染客户端之间的可靠交换之间取得平衡。我们预计它将随着行业状态的发展而以版本化的方式演变。

此预览表面支持两种"工作流"，*镜面*和*金属度*。

.. _straightAlphaPreviewSurface:

:usda:`UsdPreviewSurface` 的所有颜色输入都是 straight alpha（无预乘）。

在 USD 的高性能光栅化渲染器 Storm 中，我们决定在 authored opacity 时在光照计算之前预乘。Storm 的当前架构让我们能够正确处理大多数用例，除了 :usda:`diffuseColor` 连接到 :ref:`UsdUVTexture 的<spec_usdpreviewsurface:texture reader>` :usda:`rgb` 输出的 mipmapped 4 通道纹理，以及 :usda:`opacity` 连接到不同数据源的情况。这种用例在我们工作室中相当不常见，所以我们决定近似正确的结果，这将同时预乘纹理的 alpha 和单独的 :usda:`opacity`。我们在 Storm 中使用 :usda:`UsdPreviewSurface` 的建议是，如果您必须使用 4 通道纹理，那么使用该纹理作为 :usda:`diffuseColor` 和 :usda:`opacity` 的数据源。

**节点 ID**：

* :usda:`UsdPreviewSurface`

**输入（名称 - 类型 - 回退值）**

* **diffuseColor - color3f - (0.18, 0.18, 0.18)**

  当使用金属工作流时，这被解释为 albedo。

* **emissiveColor - color3f - (0.0, 0.0, 0.0)**

  自发光组件。

* **useSpecularWorkflow - int - 0**

  此节点基本上可以在两种模式下操作：*镜面工作流*，您向 :usda:`specularColor` 输入提供纹理/值。或者，*金属工作流*，您向 :usda:`metallic` 输入提供纹理/值。根据此参数的 0 或 1 值，以下参数有条件地启用：

  * :iu:`useSpecularWorkflow = 1:（镜面工作流）`

    * **specularColor - color3f - (0.0, 0.0, 0.0)** 
      
      要使用的镜面颜色。这是 0 入射角时的颜色。边缘颜色假定为白色。根据 Schlick fresnel 近似在两种颜色之间过渡。

  * :iu:`useSpecularWorkflow = 0:（金属度工作流）`

.. _metalnessworkflowcalc:

    * **metallic - float - 0.0** 

      对金属表面使用 1，对非金属表面使用 0。- 如果 metallic 为 1，则 F0（0 度入射角的反射率）和边缘 F90 反射率将只是*Albedo*。- 如果 metallic 为 0，则在计算 F0 和 F90 时忽略*Albedo*；F0 通过 :math:`((1-ior)/(1+ior))^2` 从*ior*推导，F90 为白色。在两者之间，我们进行插值。

* **roughness - float - 0.5** 

  镜面波瓣的粗糙度。值范围从 0 到 1，从 0.0 的完美镜面表面到镜面波瓣的最大粗糙度。此值在与 GGX 或 Beckmann 波瓣一起使用之前通常会被平方。注意 roughness **仅**适用于镜面波瓣，透射波瓣（如果有）始终假定 roughness 为 0.0。

* **clearcoat - float - 0.0** 

  第二个镜面波瓣量。颜色为白色。清漆结果使用与主镜面波瓣相同的法线贴图数据计算。

* **clearcoatRoughness - float - 0.01**

  第二个镜面波瓣的粗糙度。清漆结果使用与主镜面波瓣相同的法线贴图数据计算。

.. _updateopacity:

* **opacity - float - 1.0** 

  当*opacity*为 1.0 时，图元完全不透明，如果小于 1.0，则图元半透明，当为 0 时，图元完全透明。当*opacityMode*为*transparent*时，完全透明的对象仍将接收光照响应。当*opacityMode*设置为*presence*时，光照响应将按*opacity*缩放。

* **opacityMode - token - transparent**

  此输入决定如何解释 opacity 小于一的材质，并接受两个可能值之一：*transparent*或*presence*。当值为*transparent*时，*opacity*减少非镜面光照组件的贡献以 favor 透明度，而镜面响应保持全权重。这模拟了玻璃等材料，即使是完全透明的玻璃也会产生镜面反射。当设置为*presence*时，*opacity*缩放整个光照响应，包括镜面，因此材质响应随着*opacity*降低而成比例地减弱。在此模式下，表面随着*opacity*接近零而过渡到完全透明，表现得好像对象本身正在消失，而不是通过镜面反射保持光学存在。

.. _addopacitythreshold:

* **opacityThreshold - float - 0.0** 

  *opacityThreshold*输入对于基于*opacity*输入创建几何切口很有用。值为 0.0 表示不对*opacity*输入应用遮罩，而大于 0.0 的值表示表面的渲染仅限于*opacity*大于或等于该值的区域。*opacityThreshold*的经典用途是从 opacity 输入纹理创建叶子，在这种情况下，阈值确定 opacity 纹理中将完全透明且不接收光照的部分。注意，当*opacityThreshold*大于零时，无论*opacityMode*如何，小于*opacityThreshold*的*opacity*值将不会被渲染，大于或等于*opacityThreshold*的*opacity*值将完全可见。因此，*opacityThreshold*充当如何解释*opacity*输入的开关；这种"半透明或遮罩"行为在引擎和渲染器中很常见，使 UsdPreviewSurface 更容易交换。重新创建一个还提供基于零 opacity 遮罩的半透明材质，可以通过将*opacityThreshold*设置为零并将*opacityMode*设置为*presence*来实现。

.. _updateior:

* **ior - float - 1.5** 

  折射指数，用于半透明对象和具有镜面组件的对象，包括清漆（如果 :math:`clearcoat > 0`）。

* **normal - normal3f - (0.0, 0.0, 1.0)** 

  期望切线空间中的法线 [(-1,-1,-1), (1,1,1)]。这意味着您的纹理读取器实现应提供适当缩放并准备作为切线空间法线消费的数据到此节点。如果纹理每个组件有 8 位，则必须将 scale 和 bias 分别调整为 (2.0, 2.0, 2.0, 1.0) 和 (-1, -1, -1, 0) 以满足切线空间要求。法线贴图数据通常期望线性编码。然而，许多图像写入工具自动将三通道、8 位图像的配置文件设置为 SRGB。为了防止不必要的转换，sourceColorSpace 也必须设置为 "raw"。

* **displacement - float - 0.0** 

  沿法线方向的位移。

* **occlusion - float - 1.0** 

  关于应用此材质的网格不同部分的遮挡的额外信息。遮挡仅作为表面变化信号才有意义，路径追踪器可能会选择忽略它。遮挡值为 0.0 表示表面点被表面的其他部分完全遮挡，值为 1.0 表示表面点完全未被表面的其他部分遮挡。

**输出（名称 - 类型）** 

在 UsdShade 中，按照惯例和 Usd/SdfLayer 本机可表示类型的限制，我们将 :usda:`SdfValueTypeName` 类型 :usda:`token` 分配给"丰富类型"（例如结构体）的所有输入和输出，同时允许在 :cpp:`UsdShadeInput` 和 :cpp:`UsdShadeOutput` 上使用*renderType*元数据（字符串）来携带可能对渲染器或着色系统有用的 typeName 信息。

  * **surface - token** 

  * **displacement - token** 

.. code-block:: usda

   def Shader "UsdPreviewSurface" (
       doc = "预览表面规范"
       sdrMetadata = {
          token role = "surface"
       }
   )
   {
       uniform token info:id = "UsdPreviewSurface"
   
       # 输出
       token outputs:surface
       token outputs:displacement
    
       # 输入
       color3f inputs:diffuseColor = (0.18, 0.18, 0.18) (
           doc = """使用镜面工作流时用作 diffuseColor 的参数，使用金属工作流时这被解释为 albedo。"""
       )
   
       color3f inputs:emissiveColor = (0.0, 0.0, 0.0) (
           doc = """自发光组件。"""
       )
   
       int inputs:useSpecularWorkflow = 0 (
           connectability = "interfaceOnly"
           doc = """此节点基本上可以在两种模式下操作：镜面工作流，您向"specularColor"输入提供纹理/值。或者，金属工作流，您向"metallic"输入提供纹理/值。"""
       )
    
       color3f inputs:specularColor = (0.0, 0.0, 0.0) (
           doc = """仅在镜面工作流中使用。要使用的镜面颜色。这是 0 入射角时的颜色。边缘颜色假定为白色。根据 Schlick fresnel 近似在两种颜色之间过渡。"""
       )
    
       float inputs:metallic = 0.0 (
           doc = """仅在金属度工作流中使用。金属表面为 1，非金属为 0。- 如果 metallic 为 1，则 F0（0 度入射角的反射率）和边缘 F90 反射率将只是 Albedo。- 如果 metallic 为 0，则在计算 F0 和 F90 时忽略 Albedo；F0 通过 ((1-ior)/(1+ior))^2 从 ior 推导，F90 为白色。在两者之间，我们进行插值。"""
       )
    
       float inputs:roughness = 0.5 (
           doc = """镜面波瓣的粗糙度。值范围从 0 到 1，从 0.0 的完美镜面表面到镜面波瓣的最大粗糙度。此值在与 GGX 或 Beckmann 波瓣一起使用之前通常会被平方。"""
       )
    
       float inputs:clearcoat = 0.0 (
           doc = """第二个镜面波瓣量。颜色为白色。清漆结果使用与主镜面波瓣相同的法线贴图数据计算。"""
       )
    
       float inputs:clearcoatRoughness = 0.01 (
           doc = """第二个镜面波瓣的粗糙度。清漆结果使用与主镜面波瓣相同的法线贴图数据计算。"""
       )
    
       float inputs:opacity = 1.0 (
           doc = """材质的 opacity。"""
       )
   
   
       float inputs:opacityThreshold = 0.0 (
           connectability = "interfaceOnly"
           doc = """用于确定将被视为完全透明的 opacity 值的阈值。值为 0.0 表示不对 opacity 输入应用遮罩，而大于 0.0 的值表示表面的渲染仅限于 opacity 大于或等于该值的区域。注意，当 opacityThreshold 大于零时，小于 opacityThreshold 的 opacity 值将不会被渲染，大于或等于 opacityThreshold 的 opacity 值将完全可见。"""
       )
   
       float inputs:ior = 1.5 (
           doc = """折射指数，用于半透明对象和具有镜面组件的对象，包括清漆（如果 clearcoat > 0）。"""
       )
   
       normal3f inputs:normal = (0.0, 0.0, 1.0) (
           doc = """期望切线空间中的法线 [(-1,-1,-1), (1,1,1)]。这意味着您的纹理读取器实现应提供适当缩放并准备作为切线空间法线消费的数据到此节点。如果纹理每个组件有 8 位，则必须将 scale 和 bias 分别调整为 (2.0, 2.0, 2.0, 1.0) 和 (-1, -1, -1, 0) 以满足切线空间要求。法线贴图数据通常期望线性编码。然而，许多图像写入工具自动将三通道、8 位图像的配置文件设置为 SRGB。为了防止不必要的转换，sourceColorSpace 也必须设置为 "raw"。"""
       )
   
       float inputs:displacement = 0.0 (
           doc = """沿法线方向的位移。"""
       )
   
       float inputs:occlusion = 1.0 (
           doc = """遮挡信号。这提供了关于应用此材质的网格不同部分的遮挡的额外信息。遮挡仅作为表面变化信号才有意义，路径追踪器可能会选择忽略它。遮挡值为 0.0 表示表面点被表面的其他部分完全遮挡，值为 1.0 表示表面点完全未被表面的其他部分遮挡。"""
       )
   }

纹理读取器 
##############

可用于读取 UV 纹理（包括 Mari UDIM 等平铺纹理）的节点。

.. _updateudim:

.. note:: UDIM 平铺约束
   
   为了保持交换简单并帮助高效处理 UDIM 纹理：
   
   * **我们规定 U 方向最多十个平铺**
   * **我们规定平铺必须在 [1001, 1100] 范围内**


**节点 ID**：

* :usda:`UsdUVTexture`

**输入（名称 - 类型 - 回退值）**

* **file - asset - <空字符串>** 
  
  纹理的路径。遵循 1.36 MaterialX 规范，Mari UDIM 替换在*file*值中使用 "<UDIM>" token，因此在 USD 中，我们可能会看到值 :filename:`@textures/occlusion.<UDIM>.tex@`

* **st - float2 - (0.0, 0.0)** 

  用于获取此纹理的纹理坐标。此节点定义从 st 到 uv 到图像空间的数学/笛卡尔映射：(0, 0) *st* 坐标映射到采样纹理图像**左下角**的 (0, 0) *uv* 坐标，如在监视器上查看，而 (1, 1) *st* 坐标映射到采样纹理图像**右上角**的 (1, 1) *uv* 坐标，如在监视器上查看。有关更多详细信息，请参阅 :ref:`spec_usdpreviewsurface:USD 中的纹理坐标方向`。

* **wrapS - token - useMetadata** 

  读取此纹理时的包裹模式。可能的值：

    * *black*：读取器在单位正方形外返回透明黑色 (0.0, 0.0, 0.0, 0.0)。

    * *clamp*：在单位正方形外扩展边缘值

    * *repeat*：在单位正方形外重复纹理

    * *mirror*：在单位正方形外翻转并重复纹理

    * *useMetadata*：在纹理文件本身中查找**wrapS**和**wrapT**元数据，这些元数据预期为字符串值字段，其值为*black、clamp、repeat*或*mirror*之一。如果纹理不包含此类元数据，则回退到***black*。**如果纹理格式（如 Pixar *tex*文件）已经有自己存储此数据的约定，则纹理加载器实现有责任转换为此处枚举的预期值。

* **wrapT - token - useMetadata** 

  读取此纹理时的包裹模式。与 wrapS 相同的选项和注意事项。

* **fallback - float4 - (0.0, 0.0, 0.0, 1.0)** 

  无法读取纹理时使用的回退值。

* **scale - float4 - (1.0, 1.0, 1.0, 1.0)** 

  应用于纹理所有组件的缩放。

    :math:`output = textureValue * scale + bias`

* **bias - float4 - (0.0, 0.0, 0.0, 0.0)** 

  应用于纹理所有组件的偏置。

    :math:`output = textureValue * scale + bias`

.. _addsourcecolorspace:

* **sourceColorSpace - token - auto** 

  指示源纹理编码的色彩空间的标志。可能的值：

    * *raw*：按从纹理读取的方式使用纹理数据，不将其标记为使用特定色彩空间。

    * *sRGB*：读取时将纹理标记为 sRGB。纹理将使用 sRGB 传输曲线读取，但不针对 sRGB 色域进行过滤。

    * *auto*：检查纹理文件本身中的 gamma/色彩空间元数据；如果元数据指示 sRGB，则将纹理标记为*sRGB*。如果未找到相关元数据，如果纹理是 8 位且有 3 个通道，或者是 8 位且有 4 个通道，则将纹理标记为*sRGB*。否则，不将纹理标记为*sRGB*，并按从纹理读取的方式使用纹理数据。

**输出**

.. _eliminatergba:

  * **r - float, g - float, b - float, a - float, rgb - float3** 

    输出一个或多个值。如果纹理是每个组件 8 位 [0, 255]，值将首先转换为浮点 [0, 1] 并应用指示的任何转换（偏置、缩放）。否则，它只会应用任何转换（偏置、缩放）。如果单通道纹理馈送到 :usda:`UsdUVTexture`，**rgb**输出的**r、g**和**b**组件将重复通道的值，而单个**a**输出将设置为 1.0。如果双通道纹理馈送到 UsdUVTexture，**rgb**输出的**r、g**和**b**组件将重复第一个通道的值，而单个**a**输出将设置为第二个通道的值。

.. code-block:: usda

   def Shader "UsdUVTexture" (
       doc = """纹理节点规范表示可用于读取 UV 纹理（包括 Mari UDIM 等平铺纹理）的节点。
       
       从纹理文件读取并输出一个或多个值。如果纹理每个组件有 8 位，[0, 255] 值将首先转换为 [0, 1] 范围内的浮点，然后应用指示的任何转换（偏置、缩放）。否则，只应用指示的任何转换（偏置、缩放）。
       如果单通道纹理馈送到 UsdUVTexture，rgb 输出的 r、g 和 b 组件将重复通道的值，而单个 'a' 输出将设置为 1.0。
       如果双通道纹理馈送到 UsdUVTexture，rgb 输出的 r、g 和 b 组件将重复第一个通道的值，而单个 'a' 输出将设置为第二个通道的值。
       如果三通道纹理馈送到 UsdUVTexture，rgb 输出的 r、g 和 b 组件将包含分配的纹理通道的值，而单个 'a' 输出将设置为 1.0。
   """
       sdrMetadata = {
           token role = "texture"
       }
   )
   {
       uniform token info:id = "UsdUVTexture"
   
       asset inputs:file = @@ (
           connectability = "interfaceOnly"
           doc = """此节点使用的纹理的路径。"""
       )
   
       float2 inputs:st (
           doc = """此输入提供纹理坐标。它通常连接到将提供纹理坐标的（primvar）节点。"""
       )
   
       token inputs:wrapS = "useMetadata" (
           connectability = "interfaceOnly"
           doc = """<选项> black, clamp, repeat, mirror, useMetadata。"""
       )
   
       token inputs:wrapT = "useMetadata" (
           connectability = "interfaceOnly"
           doc = """<选项> black, clamp, repeat, mirror, useMetadata。"""
       )
   
       float4 inputs:fallback = (0.0, 0.0, 0.0, 1.0) (
           doc = """没有连接纹理时要使用的回退值。"""
           sdrMetadata = {
               token defaultInput = "1"
           }
       )
   
       float4 inputs:scale = (1.0, 1.0, 1.0, 1.0) (
           connectability = "interfaceOnly"
           doc = """应用于纹理所有组件的缩放。value * scale + bias"""
       )
   
       float4 inputs:bias = (0.0, 0.0, 0.0, 0.0) (
           connectability = "interfaceOnly"        
           doc = """应用于纹理所有组件的偏置。value * scale + bias"""
       )
   
       token inputs:sourceColorSpace = "auto" (
           connectability = "interfaceOnly"
           doc = """<选项> raw, sRGB, auto。指示源纹理编码的色彩空间的标志。"""
       )
   
       float outputs:r ( 
           doc = "输出红色通道。"
       )
   
       float outputs:g (
           doc = "输出绿色通道。"
       )
   
       float outputs:b (
           doc = "输出蓝色通道。"
       )
   
       float outputs:a (
           doc = "输出 alpha 通道。"
       )

       float3 outputs:rgb (
           doc = """输出红色、绿色和蓝色通道，或从纹理读取的法线贴图的 x,y,z 数据。"""
       )
   }

Primvar 读取器
##############

Primvar 读取器节点为着色网络提供消费（可能）表面变化数据的能力，这些数据定义在几何体上（:ref:`UsdGeomPrimvars <glossary:Primvar>`），包括纹理坐标。与 :usda:`UsdUVTexture` 节点相反，后者具有一组固定的"常见"输出，其中多个可能在着色网络中被消费，我们认为 Primvar 读取器节点更清晰地表示为"可变类型"节点，其类型由它从几何体消费的 primvar 数据的类型决定。按照惯例，对于具有可变类型输入/输出的节点，我们在 :usda:`info:id` 名称中包含该信息，以确保我们为每个实现都有唯一的标识符。我们展示 :usda:`float2` 实例化，其他允许的实例化为 :usda:`float`、:usda:`float3`、:usda:`float4`、:usda:`int`、:usda:`string`、:usda:`normal`、:usda:`point`、:usda:`vector`、:usda:`matrix`。:usda:`normal`、:usda:`point`和 :usda:`vector`的基础数据类型是 :usda:`float3`，:usda:`matrix`的基础类型是 :usda:`matrix4d`。注意*color*不是类型之一；我们省略它有两个原因：

    #. 节点或渲染器不需要基于知道 primvar 具有*color*角色的特殊处理。

    #. 一些着色系统和渲染器假设*color*意味着*color3f*。我们希望尽可能轻松地服务和连接 4 通道颜色以及 3 通道。USD 中 :usda:`SdfValueType`为 :usda:`color3f`或 :usda:`float3`的任何 primvar 将成功绑定到 :usda:`float3`类型的 Primvar 读取器，USD 中 :usda:`SdfValueType`为 :usda:`color4f`或 :usda:`float4`的任何 primvar 将成功绑定到 :usda:`float4`类型的 Primvar 读取器。

:bu:`UsdPrimvarReader <TYPE> 的模板化定义`

**节点 ID**：

* :usda:`UsdPrimvarReader_TYPE`

**输入**

.. _varnamefromtokentostring:

* **varname - string - <空字符串>** 

  要从网格读取的 primvar 的名称

* **fallback - TYPE** 

  如果几何体获取失败则返回的回退值。

**输出**

* **result - TYPE** 

  几何体获取的结果。当 :usda:`UsdPrimvarReader` 节点用于从网格获取颜色数据时，此数据假定已准备好供 :usda:`UsdPreviewSurface` 节点消费。无需考虑预乘。

这里，例如，是 :usda:`float2`变体：

**节点 ID**：

* :usda:`UsdPrimvarReader_float2`

**输入（名称 - 类型 - 回退值）**

* **varname - string - <空字符串>** 
          
  要从网格读取的 primvar 的名称

* **fallback - float2 - (0.0, 0.0)** 
          
  如果几何体获取失败则返回的回退值。

**输出**

* **result - float2** 

  几何体获取的结果

.. code-block:: usda

   class "UsdPrimvarReader" (
       sdrMetadata = {
           token role = "primvar"
       }
   )
   {
       string inputs:varname  (
           connectability = "interfaceOnly"
           doc = """要从几何体获取的 primvar 的名称。"""
           sdrMetadata = {
               token primvarProperty = "1"
           }
       )    
   }
   
   def Shader "UsdPrimvarReader_float2" (
       inherits = </UsdPrimvarReader>
   )
   {
       uniform token info:id = "UsdPrimvarReader_float2"
   
       float2 inputs:fallback = (0.0, 0.0) (
           doc = """获取失败时要返回的回退值。"""
           sdrMetadata = {
               token defaultInput = "1"
           }
       )
   
       float2 outputs:result
   }

Transform2d
###########

接受 2d 输入并对其应用仿射变换的节点。这对于变换 2d 纹理坐标特别有用，对应于：

    * MDL `rotation_translation_scale <http://raytracing-docs.nvidia.com/mdl/base_module/index.html#base#>`_函数的 2D 子集

    ..

    * `glTF KHR_texture_transform 扩展 <https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_texture_transform>`_ -  modulo glTF 使用弧度而不是度数，以及前面提到的 glTF 中倒置的纹理坐标系

    ..

    * MaterialX 中由**vector2**版本的**multiply、rotate、add**节点链组成的 Nodegraph。

此节点提供的完整变换是标准的 SRT，即：

:math:`result = in * scale * rotate * translation`

.. note:: :usda:`UsdTransform2d` 节点变换纹理坐标，而不是纹理本身，因此要获得移动、调整大小或旋转应用到表面的图像的效果，您必须应用与您期望图像移动方式的**逆**变换。

**节点 ID**：

* :usda:`UsdTransform2d`

**输入（名称 - 类型 - 回退值）**

* **in - float2 - (0.0, 0.0)** 

  要由此节点变换的输入数据。例如，您可以将 float2 primvar 读取器的输出连接到此输入以变换它。

* **rotation - float - (0.0)**

  绕原点的逆时针旋转（度）。

* **scale - float2 - (1.0, 1.0)** 

  绕原点应用于数据所有组件的缩放。

* **translation - float2 - (0.0, 0.0)** 

  应用于数据所有组件的平移。

**输出**

* **result - float2** 

  输出变换后的 :usda:`float2`值。

.. code-block:: usda

   #usda 1.0
   
   def Shader "UsdTransform2d" (
       doc = """Transform 2d 表示可用于变换 2d 数据（例如纹理坐标）的节点。
       节点应用以下变换：in * scale * rotate + translation"""
       sdrMetadata = {
           token role = "math"
       }
   )
   {
       uniform token info:id = "UsdTransform2d"
   
       float2 inputs:in = (0.0, 0.0) (
           doc = """此输入提供数据。它通常连接到将提供数据的 UsdPrimvarReader_float2。"""
       )
       float inputs:rotation = (0.0) (
           connectability = "interfaceOnly"
           doc = """绕原点的逆时针旋转（度），应用于数据的所有组件。"""
       )
       float2 inputs:scale = (1.0, 1.0) (
           connectability = "interfaceOnly"
           doc = """绕原点应用于数据所有组件的缩放。"""
       )
       float2 inputs:translation = (0.0, 0.0) (
           connectability = "interfaceOnly"
           doc = """应用于数据所有组件的平移。"""
       )
       float2 outputs:result (
           doc = "输出变换后的 float2 值。"
       )
   }

USD 示例
==========

这里是使用前节点的示例。

.. code-block:: usda

   #usda 1.0
   (
      upAxis = "Z"
   )
   
   def Material "mat"
   {
       #
       # 材质可用的输出，它们通常连接到表面节点的输出。
       #
       token outputs:surface.connect      = </mat/pbrMat1.outputs:surface>
       token outputs:displacement.connect = </mat/pbrMat1.outputs:displacement>
   
       #
       # 公共接口示例：这是您可以定义材质公共接口的方式
       # 这是工具快速检测材质网络中可调参数的简便方法
       #
       float inputs:ior = 1.9 # 参见从 </mat/pbrMat1.inputs:ior> 到此属性的连接
   
       #
       # 仅用于切线空间法线贴图的参数
       # 注意：目前，我们只支持一个切线帧
       #
       # 详细信息：在您的几何体中用于切线的 primvar 的名称。
       # 默认值："tangents"
       string inputs:frame:tangentsPrimvarName = "tangents"
   
       # 详细信息：在您的几何体中用于副法线的 primvar 的名称
       # 默认值："binormals"
       string inputs:frame:binormalsPrimvarName = "binormals"
   
       # 详细信息：用于计算切线帧的纹理坐标的名称。建议使用 Mikktspace 或类似方法以保持一致性
       # 默认值："st"
       string inputs:frame:stPrimvarName = "st"
   
       #
       # 预览表面对象。
       #
       def Shader "pbrMat1"
       {
           # 指示节点的类型。
           uniform token info:id = "UsdPreviewSurface"
   
           # 此着色器中可用的输出。
           token outputs:surface
           token outputs:displacement
   
           # 材质输入
           int inputs:useSpecularWorkflow       = 0
           color3f  inputs:diffuseColor.connect = </mat/baseColorTex.outputs:rgb>
           color3f  inputs:specularColor        = (0, 0, 0)
           color3f  inputs:emissiveColor        = (0, 0, 0)
           float    inputs:displacement         = 0.0
           float    inputs:opacity              = 1.0
           float    inputs:opacityThreshold     = 0.0
           float    inputs:roughness            = 0.01
           float    inputs:metallic.connect     = </mat/metallicTex.outputs:r>
           float    inputs:clearcoat.connect    = </mat/clearcoatTex.outputs:r>
           float    inputs:clearcoatRoughness.connect = </mat/clearcoatTex.outputs:g>
           float    inputs:occlusion.connect    = </mat/PrimvarOcclusion.outputs:result>
           normal3f inputs:normal.connect       = </mat/normalTex.outputs:rgb>
           float    inputs:ior.connect          = </mat.inputs:ior>
       }
   
   
       #
       # 绑定到由 "Primvar" 节点读取的纹理坐标的纹理节点
       #
       def Shader "baseColorTex"
       {
           uniform token info:id = "UsdUVTexture"
           float4 inputs:fallback = (0, 1, 0, 1)
           asset inputs:file = @mat_baseColor.png@
           float2 inputs:st.connect = </mat/PrimvarSt1.outputs:result>
           token inputs:wrapS = "black"
           token inputs:wrapT = "clamp"
           float3 outputs:rgb
           float outputs:a
       }
   
       def Shader "PrimvarSt1"
       {
           uniform token info:id = "UsdPrimvarReader_float2"
           string inputs:varname = "st1"
           float2 outputs:result
       }
   
       def Shader "metallicTex"
       {
           uniform token info:id = "UsdUVTexture"
           float4 inputs:fallback = (0.3, 0, 0, 1)
           asset inputs:file = @mat_metallic.png@
           float2 inputs:st.connect = </mat/PrimvarSt1.outputs:result>
           float outputs:r
       }
   
       def Shader "clearcoatTex"
       {
           uniform token info:id = "UsdUVTexture"
           float4 inputs:fallback = (.5, .5, .5, .5)
           asset inputs:file = @mat_clearcoat.png@
           float2 inputs:st.connect = </mat/PrimvarSt1.outputs:result>
           float outputs:r
           float outputs:g
       }
   
   
       #
       # 示例：使用辅助纹理坐标进行 UV 的纹理
       #
       def Shader "normalTex"
       {
           uniform token info:id = "UsdUVTexture"
           float2 inputs:st.connect = </mat/PrimvarSt.outputs:result>
           float4 inputs:scale = (2.0, 2.0, 2.0, 2.0)
           float4 inputs:bias  = (-1.0, -1.0, -1.0, -1.0)
           float3f outputs:rgb
       }
   
       def Shader "PrimvarSt"
       {
           uniform token info:id = "UsdPrimvarReader_float2"
           string inputs:varname.connect = </mat.inputs:frame:stPrimvarName>
           float2 outputs:result
       }
   
   
       #
       # 示例：网格中的 Primvar 数据在材质中使用。
       #
       def Shader"PrimvarOcclusion"
       {
           uniform token info:id = "UsdPrimvarReader_float"
           float inputs:fallback = 1.0
           string inputs:varname = "ao"
           float outputs:result
       }
   }
   
   def Mesh "plane1"
   {
       float3[] extent = [ (-0.5, -0.1, -0.5), (0.5, 0.1, 0.5)]
       int[] faceVertexCounts = [4, 4]
       int[] faceVertexIndices = [0, 1, 4, 3, 1, 2, 5, 4]
       normal3f[] normals = [(0, 1, 0), (0, 1, 0), (0, 1, 0), (0, 1, 0), (0, 1, 0), (0, 1, 0)]
       point3f[]  points = [(-0.5, 0, 0.5), (0, 0, 0.5), (0.5, 0, 0.5), (-0.5, 0, -0.5), (0, 0, -0.5), (0.5, 0, -0.5)]
       float[] primvars:ao = [0, 0.5, 1, 1, 0.1, 1] (
           interpolation = "vertex"
       )
       int[] primvars:ao:indices = [0, 1, 4, 3, 2, 5]
   
       texCoord2f[] primvars:st = [(0, 0), (0.5, 0), (0.5, 1), (0, 1), (1, 0), (1, 1)] (
           interpolation = "vertex"
       )
       int[] primvars:st:indices = [0, 1, 4, 3, 2, 5]
       texCoord2f[] primvars:st1 = [(0, 0), (0.5, 0), (0.5, 1), (0, 1), (1, 0), (1, 1)] (
           interpolation = "vertex"
       )
       int[] primvars:st1:indices = [0, 1, 4, 3, 2, 5]
       uniform token subdivisionScheme = "none"
   
       rel material:binding = </mat>
   }

其他说明
===========

USD 中的纹理坐标方向
#####################################

为了实现使 USD 成为可靠且简单（尽可能）的交换标准的目标，我们要求 USD 中的所有纹理坐标遵循相同的坐标系，这样就不会有任何关于纹理坐标在被我们的 :ref:`纹理读取器节点<spec_usdpreviewsurface:texture reader>`消费时是否需要"翻转"的问题。我们规定的坐标系遵循笛卡尔坐标系：如果我们在同一监视器上查看轴对齐的四边形和纹理图像，四边形的左下角应该是 (0, 0) *st*坐标，它映射到图像的左下角作为 (0, 0) *uv*坐标。更具体地说，对于四边形的四个顶点，按顺序，*st*坐标应为 [ (0, 0), (1, 0), (1, 1), (0, 1) ]。

此映射由 MaterialX 和 MDL 共享，但不幸的是 glTf 不共享，因此在 glTf 和 USD 之间转换时，纹理坐标必须在被纹理读取器消费之前"t 翻转"（即 :math:`tFinal = 1.0 - t`）。

作为实现细节，因为大多数图像/纹理读取包（包括 OpenImageIO）认为图像的*左上*角是 uv (0, 0)，USD 中作为 OIIO 和其他图像读取器接口的图像读取器抽象**在使其可供着色消费者使用之前将图像的布局从下到上翻转**。

粗糙度与光泽度
#######################

对于艺术家应该创作粗糙度还是光泽度，没有广泛的共识。粗糙度*通常*在金属工作流中使用，然而 `Unity 在其金属和镜面工作流中都暴露光泽度（作为"Smoothness"）<https://docs.unity3d.com/Manual/StandardShaderMetallicVsSpecular.html>`_，Substance Painter 提供 Metal/Roughness 和 Specular/Glossiness 预览表面，而我们选择在 :usda:`UsdPreviewSurface` 中为金属度和镜面都暴露粗糙度。因此，当使用 :usda:`UsdPreviewSurface`作为可能在不同意系统之间的传输时，我们必须对为光泽度与粗糙度生成的纹理和默认值敏感。

幸运的是，两者之间的转换很容易：:math:`roughness = 1 - glossiness`。更幸运的是，:usda:`UsdUVTexture`上的*scale*和*bias*输入允许我们高效地编码此转换，无需额外节点或修改纹理。如果您有一个作为光泽度输入生成的纹理，那么只需设置：

    * scale = -1.0

    * bias = 1.0

在用于将纹理馈送到 :usda:`UsdPreviewSurface`的*roughness*输入的 :usda:`UsdUVTexture`上（和/或对任何创作的默认值应用相同的反转）。

版本变更
===================

版本 2.0 - 初始公共规范
##########################################

`USD 预览表面提案版本 2.0 <https://openusd.org/files/UsdPreviewSurfaceProposal_v2_0.pdf>`_

版本 2.2 - 类型变更前
#################################

从版本 2.0...

    * 添加 :ref:`spec_usdpreviewsurface:transform2d`

    * 添加 :ref:`opacityThreshold <addopacitythreshold>`并澄清 UsdPreviewSurface 的*opacity*行为

`USD 预览表面提案版本 2.2 <https://openusd.org/files/UsdPreviewSurfaceProposal_v_2_2.pdf>`_

版本 2.3
###########

从版本 2.2...

    * :ref:`将 UsdPrimvarReader.varname 输入的类型从 token 更改为 string <varnamefromtokentostring>`。此后，:usda:`token`保留用于呈现固定选择集的"类枚举"输入，以及作为 :usda:`struct`用户类型的占位符类型。注意，材质上的接口输入，如本文档示例中的 :usda:`inputs:frame:st`，现在也应该是字符串值。

    * :ref:`消除 UsdUVTexture.rgba 输出 <eliminatergba>`。常见着色系统中不支持四通道颜色，Usd 节点本身也不需要四通道颜色，更喜欢单独的*rgb*和*a*输出，它们仍然存在。

    * :ref:`更改金属材质的 F0 计算 <metalnessworkflowcalc>`以更好地匹配类似艺术家友好着色模型的期望。当 :usda:`UsdPreviewSurface.metallic`为 1 时，F0 和 F90 反射率都将等于 :usda:`diffuseColor`。

    * :ref:`在 UsdUvTexture 上创建名为 sourceColorSpace 的新输入 <addsourcecolorspace>`，可能的 token 值为*raw*、*sRGB*和*auto*（*auto*为默认值）。用户现在应该更好地控制纹理读取的色彩空间。

    * :ref:`添加详细说明 UsdPreviewSurface 预乘 alpha 预期输入行为的说明 <straightalphapreviewsurface>`。:usda:`UsdPreviewSurface`的所有颜色输入都是 straight alpha（无预乘）。包括 USD 高性能光栅化渲染器 Storm 的特定建议。

    * :ref:`澄清 UsdPreviewSurface.opacityThreshold 输入的行为 <addopacitythreshold>`。非零 :usda:`UsdPreviewSurface.opacityThreshold`充当二元截止，用于确定在什么 :usda:`opacity`值下将渲染表面。

版本 2.4
###########

从版本 2.3...

    * :ref:`更新 UsdPreviewSurface.ior 输入的描述。<updateior>`澄清 :usda:`ior`输入也可用于镜面组件的计算，包括清漆（当 :math:`UsdPreviewSurface.clearcoat > 0`时）。

版本 2.5
###########

从版本 2.4...
    * :ref:`更新 UDIM 规范以包含平铺 1100。<updateudim>`将基线 UDIM 平铺支持从 1001-1099（含）更改为 1001-1100。这允许 10x10 的 UDIM 平铺网格。

版本 2.6 - 当前头部
##########################

从版本 2.5...
    * :ref:`添加 opacityMode 以不同处理 zero opacity 的材质。<updateopacity>` `opacityMode`的`transparent`是之前的 2.5 规范行为，其中 opacity = 0 的材质仍然接收镜面反射，`opacityMode`的`presence`导致完全透明的材质不接收光照响应。