=========================================
使 UsdLux 适应渲染器的需求
=========================================

.. include:: rolesAndUtils.rst
.. include:: <isonum.txt>

.. note::
   此提案已实施。本文档仅作为历史参考，可能已过时。有关最新文档，请参阅
   `UsdLux 概述页面 <api/usd_lux_page_front.html>`_。

版权所有 |copy| 2020, Pixar Animation Studios, *版本 1.4*

.. contents:: :local:


背景和目标
====================

UsdLux 旨在促进 DCC 之间*以及*渲染器之间的灯光交换。其声明性模式提供了独立于任何特定渲染器实现的、可记录的规范，有利于交换。然而，以声明方式表示灯光的权衡是，它隐藏了许多高质量渲染器（包括 RenderMan，Pixar 的持续最高优先级）实际上将灯光表示为着色网络或非常类似于着色网络的事实。我们最初的评估是，可扩展的灯光和 LightFilters 的组合可能足够丰富，可以为灯光提供着色器网络功能，同时保持可互换性的可能性，因为 LightFilters 本质上编码了一系列修改灯光输出的着色器链，但我们收到的反馈表明并非如此。特别是，一些渲染器（包括即将推出的 RenderMan）支持用模式网络驱动灯光**输入**。当我们考虑扩展着色器在 UsdLux 中的作用时，我们还重新考虑如何组织 LightFilters，以及如何编码灯光"portal"。

此外，随着我们通过 Hydra 将 UsdLux 集成到 RenderMan 的经验，我们遇到了纯基于模式的方法的局限性，我们希望解决这些问题；主要问题是每个渲染器都有自己每种核心灯光类型的"签名"，与 UsdLux 模式不完全匹配，因此需要重新映射和转换过程，理想情况下应该是数据驱动的，但目前必须在 Hydra 渲染委托中大量硬编码。

我们提议通过赋予 UsdLux 我们的 UsdShade 模式的特性来解决所有这些问题，以便我们可以更像着色网络一样处理灯光、灯光过滤器及其输入（通过 usdImaging 和 Hydra 到渲染委托），这是*数据驱动的*，而不会损害核心模式的可互换性。在接下来的部分中，我们将回顾一些相关的核心 USD 功能，最后提出一个提案，虽然可能在数据上向后不兼容，但应该与今天的 UsdLux 在 API 上 largely compatible。我们将在整个过程中引用 RenderMan，但我们相信分析也适用于其他顶级渲染器。

USD 中的基础技术
================================

Sdr
###

:usdcpp:`SdrRegistry` 是 USD 动态发现由任何消费系统（通过插件）定义的着色器并将其接口映射到 USD 熟悉的类型、概念和 GUI 元素的机制。对于 RenderMan（和大多数其他高质量渲染器），灯光、灯光过滤器、积分器和显示过滤器都是很好地映射到"着色器"概念的插件（一些插件类型与渲染器的交互比模式着色器更丰富，但从创作和数据传输的角度来看，将它们视为着色器通常就足够了）。

虽然 Sdr 确实依赖插件来定位着色器定义并解析这些定义，但定义本身要么是着色器资产（在 OSL 的情况下），要么是元数据文件，如 RenderMan 已经为其客户端维护的*args*文件。鉴于每个渲染器都以自己的方式定义其灯光，并且任何希望通过 Hydra 渲染委托进行渲染的渲染器已经在构建和发布基于 USD 的插件，我们相信 Sdr 为渲染器提供了一种灵活的方式，将其自己的灯光定义调整为 USD 生态系统已知的形式。

USD 模式 
###########

将灯光完全表示为基于 Sdr 的着色器的**限制**是，Sdr 的动态和流动性质无法提供任何标准化着色器类或类型的机制，因此它无法帮助我们定义跨渲染器交换的标准 - 此分析扩展到在 OpenUSD 论坛上建议的模式，即将灯光绑定到 UsdShadeMaterials 以实现灯光着色器网络的完全表现力。灯光的跨渲染器交换是 UsdLux 的全部意义所在，除了提供某些核心编码和行为（如灯光链接）外，还提供了一些常见的具体灯光模式，大多数 DCC 和渲染器都应该能够解释。USD 将图形概念规范化为模式的方法在几何体、材质和骨骼蒙皮数据方面非常成功，并且在体积和空间音频方面正在进行中，一些 VFX 工作室甚至早在 Hydra 支持 UsdLux 之前就已经开始在其自己的管线中使用 UsdLux 灯光进行交换。

USD 中的模式有两个组件：

    * **动态运行时组件**，完全是数据驱动的，为核心 USD 值解析和客户端及 GUI 提供关于模式定义的属性（名称、类型、默认值等）的信息。此功能的中心是 :cpp:`UsdSchemaRegistry`，它在运行时消费描述模式的 USD 文件。要使模式参与此机制，只需要合适的 USD 文件（通常由 :program:`usdGenSchema` 生成）和对 :filename:`plugInfo.json` 文件的修改。

    ..

    * **编译的 API 类**，包含各种模式属性的命名访问器（以帮助稳健地编码/解码模式）并提供挂起特定于模式的行为的地方，例如基于模式原始数据的计算。虽然模式在我们使用的所有 DCC 中维护稳健的导入/导出*以及*管线使用方面都证明有价值，但我们用于版本化/演进模式的技术过于重量级，无法处理频繁的变更。

将灯光接口表示为模式允许灯光无缝集成到基于 USD 的工具中，就像其他基于模式的图元一样，无需了解或咨询不同的定义系统如 Sdr。最近完成的 USD 核心工作允许应用（单一和多重）模式与图元的主要模式类型一起贡献到图元的"定义"。这意味着如果渲染器遵循 UsdLux 提供的通过应用 API 模式扩展核心灯光类型的指导，那么灯光的*完全配置、渲染器特定的定义*将通过核心方法如 UsdPrim::GetProperties() 和 usdview 中的 GUI 向客户端可用。

不太清楚的是，渲染器特定灯光扩展的代码生成的 C++ 和 python 接口是否有用，但我们相信我们可以利用上述模式的两个半部分之间的分离，允许渲染器提供者仅生成照明相关模式的动态运行时组件（如果他们希望的话）。鉴于插件通常不（不能）提供可链接的 API，我们认为这可能比完整的模式生成更有用，并且还允许渲染器为 USD 消费提供有用信息，而无需自身*链接*到 USD。

UsdImaging 和 Hydra
####################

UsdImaging 为其支持的每种 :cpp:`UsdLuxLight` 类型提供具体的适配器类（并非所有类型都已支持），尽管它们目前做的只是用 Hd 级别定义的类似于 UsdLux 图元类型名称的灯光类型 token 填充 Sprim。成像适配器肯定需要用于更复杂的灯光类型如 :cpp:`UsdLuxGeometryLight`，尽管对于大多数灯光类型，如果（如独立请求的那样）usdImaging 能够为具体图元类型利用基类适配器，那么通用的 :cpp:`UsdLuxLight` 基适配器就足够了。

但当前机制的关键问题是如何定义渲染委托通过 Hydra 获取特定灯光参数的值和信息。目前，:cpp:`HdSceneDelegate` 提供 :cpp:`GetLightParamValue()` 方法，允许渲染委托按名称查询灯光参数；这需要知道要使用的正确名称，Hd 尝试通过在 :cpp:`HdLightTokens` 中定义核心灯光 token 来提供。这些 token 最终 baked in UsdLux 命名约定，定义它们的文件以及消费它们的渲染委托必须与 UsdLux 的任何更改保持同步。正是这种组织在 hdPrman 中支持灯光方面产生了迄今为止最大的摩擦，因为 hdPrman 必须将其自己的灯光插件参数名称映射到 HdLightTokens 名称以查询所需的数据，并且它必须这样做，**无论**是否为相应参数创作了任何数据。

相比之下，Hydra 已经使用 :cpp:`SdrRegistry` 作为其将材质着色网络身份从场景委托传输到渲染委托的方式，hdPrman 使用它以完全数据驱动的方式处理材质网络。如果我们在 Hydra 中将灯光（等）表示为基于 SdrRegistry 的着色器，我们预计它将大大简化并使 hdPrman（和其他渲染委托）现有的灯光和灯光过滤器处理更可维护。

提案
=========

目前灯光和灯光过滤器完全基于模式，假设 Hd 将反映新灯光类型的 USD 模式，或者渲染委托必须只知道从场景委托查询的正确名称。此外，:cpp:`UsdLuxLight` 没有任何可连接的内容：*filters*关系允许指定线性链的 :cpp:`UsdLuxLightFilter`，充当修饰符着色器，但这就是程序化定制的范围。我们提议赋予 USD 中的灯光和灯光过滤器以下 Sdr 和 UsdShade 的特性，导致 UsdLux、UsdImaging 和 Hd 的核心更改，我们将在后续部分中进一步探讨这些细节。

    * **UsdLuxLights 和 UsdLuxLightFilters 将变得可连接，就像 UsdShadeNodeGraph**。这将允许任何灯光输入参数由着色网络（由灯光封装）驱动，如果有用，允许渲染器将灯光的多个计算作为输出发布。无法处理更通用灯光着色网络的渲染器可以忽略连接到灯光输入的任何网络，转而消费在输入上创作的值，从而保留*基本*灯光交换。

    ..

    * **每个灯光和灯光过滤器都将有（每渲染器）Sdr 定义**，允许 Hydra 以类似于编组着色网络的方式编组灯光网络，并允许渲染器以数据驱动的方式从 UsdLux 规范转换。核心 UsdLux 灯光的 Sdr 标识符将是模式 typeName，我们将引入 PluginLight 和 PluginLightFilter 模式，用于仅使用 USD 作为通过 Hydra 将数据获取到渲染器的最方便方式的应用程序，这将允许所有相同的方式来识别 :cpp:`SdrShaderNode` 作为 :cpp:`UsdShadeShader`，而无需为每个此类灯光提供特定模式。

    ..

    * **UsdLuxLightPortal 将成为 UsdLuxPortalLight**，以反映 portal 的需求（对于 RenderMan，可能还有其他渲染器）：

        * 受益于拥有 LightFilters

        * 希望作为光源参数覆盖的来源，用于它们修改的环境（或其他）灯光

对 UsdLux 的更改
#################

使灯光可连接
*************************

在 UsdShade 中，NodeGraphs、Materials 和 Shaders 都是"可连接的"，因为它们符合**非应用**API 模式 :usdcpp:`UsdShadeConnectableAPI`，这要求所有"输入参数"放在"inputs:"属性命名空间中，所有输出放在"outputs:"命名空间中，以促进清晰的点对点连接。**我们提议创建一个新的模式域 UsdNode**，抽象可连接性、NodeGraph 和"承载 Ndr 节点定义"的概念，因为这些概念现在被认为适用于 UsdLux，可能还有其他域。我们将在其他地方探讨重构 UsdShade 和 UsdNode 的具体细节。

使可连接性成为更低级别概念的目的是使每个 :cpp:`UsdLuxLight` 和 :cpp:`UsdLuxLightFilter` 都可连接。我们相信我们可以在不大扰动 UsdLux 中的 API 的情况下做到这一点；然而，这将需要对核心编码本身进行更改，因为**每个现有灯光属性的名称将更改为以"inputs:"命名空间为前缀**。我们将调查使此更改对现有灯光资产向后兼容的成本（至少对于现有的 UsdLux usdImaging 适配器）。向后兼容性对 Pixar 来说不是高优先级，因为我们尚未在生产中认真使用 UsdLux，所以**如果向后兼容性对您很重要，请告诉我们**。

我们还提议，像 Materials 一样，**灯光应封装其着色网络**。这使得更稳健地引用灯光更容易，并且有助于交互式渲染的依赖跟踪。注意，虽然灯光和 NodeGraphs 都将封装其所有连接的着色网络，但 NodeGraph 输入不能连接到 NodeGraph 内包含的任何着色器，但灯光输入**将**可连接到（且仅连接到）灯光（或 LightFilter）内包含的着色器的输出。

将灯光与 Sdr 定义关联
***************************************

主要作为预期下游行为的文档事项，UsdLux 将规定**每个 typed (IsA) 灯光 typeName 构成 Sdr 标识符**，渲染器可以依赖它来检索灯光类型的渲染器特定定义。例如，我们期望 hdPrman 在 Sdr 标识符 "RectLight" 下注册 RenderMan 的定义（由随每个 RenderMan 版本发布的*args*文件提供），*source type*为 "ri"，使用 :usdcpp:`SdrShaderProperty` 的 :usda:`implementationName` 元数据将 :cpp:`PxrRectLight` 名称映射到 :usdcpp:`UsdLuxRectLight` 名称。

对于 UsdLux 中定义的每个具体灯光类型，我们将添加 companion API 模式作为渲染器特定扩展的基类。例如，我们将添加 :usda:`UsdLuxRectLightAPI` 应用模式。拥有此类（空）基类的目的是允许渲染器插件为其核心 UsdLux 灯光的实现包含**运行时模式定义**，这些实现派生自适当的基类：当 DCC 如 Presto 向场景添加 RectLight 时，它们可以通过简单地查找 :usda:`UsdLuxRectLightAPI` 的 TfType 派生子类来自动应用给定管线中所有注册的 Hd 渲染器的扩展。当灯光的渲染器定义"应用"到基础 UsdLux typed 图元时，它允许 USD（从 20.05 开始）配置图元的定义，以便所有工具都可以枚举和查询可用的"builtin"属性。应用 API 模式可以因此增强或修改 typed 模式的定义；一般来说，修改应极其谨慎地进行（以免我们违反 :cpp:`prim.IsA<SomeType>()` 的承诺），但可以在此处有用地利用：如果核心 :cpp:`UsdLuxRectLight` 参数之一对于特定渲染器确实没有意义（无法转换为有用的东西），那么渲染器的 RectLightAPI 子类可以使该参数":usdcpp:`hidden <UsdObject::SetHidden>`"以防止它出现在 GUI 中（usdview 尚不尊重 hidden 元数据）。

UsdLux 注册"fallback"或"universal" :usdcpp:`SdrShaderNode` 定义对于 UsdLux 灯光类型也可能有用，这样即使没有注册渲染委托，也总是可以找到任何 UsdLux 灯光类型的 Sdr 定义，渲染委托*可以*使用 fallback 定义（如果它选择直接在模式规范上建模其灯光）。这样做需要向 UsdLux 添加 :usdcpp:`NdrDiscoveryPlugin`，并共享 UsdShade 当前提供的 USD Sdr 解析器，或制定另一种解决方案来注册定义。

UsdLuxPluginLight, UsdLuxPluginLightFilter
******************************************

我们期望"发布的、管线公民"渲染委托提供 typed 和
