.. include:: ../rolesAndUtils.rst

##################
使用 USD 进行渲染
##################

本文档描述了 USD 为生成正确且可重现的渲染所提供的约定和规则。使用这些信息来帮助构建稳健的 USD 管线并为渲染配置您的资产。由于 USD 可用于交互式渲染和"最终帧"渲染，因此本文档中的一些约定将更适用于一种用例而不是另一种用例，而一些约定将适用于任何渲染用例。

.. contents:: 目录
    :local:
    :depth: 2

*****************************
配置可成像内容
*****************************

USD 的可渲染内容是任何被认为是*可成像*的内容。可成像内容通常基于几何体，如网格和曲线，但也可以是灯光、体积和物理关节等内容。可成像内容也不一定是在 3D 空间中具有特定位置的内容。例如，Scope 图元被认为是可成像的，但没有独立的位置（但可以包含一组可能具有位置和边界的其他图元）。

对于在 3D 空间中确实具有独立位置的可成像内容，USD 定义了一类称为*Xformable*的可成像对象子类。Xformable 图元可以指定有序的变换操作集（平移、缩放、旋转等）。Xformable 内容的一些示例是相机、体积和体积场、点实例器和 Xform 图元。

*几何图元*或"Gprim"是具有定义空间范围的 Xformable 图元，并直接定义一些可渲染几何体。Gprim 的一些示例是网格、NURBS 曲面、曲线、点和"内在"Gprim，如球体、立方体和圆柱体。

有关 Xformable 图元和几何图元的更多详细信息，请参阅 `UsdGeom <https://openusd.org/release/api/usd_geom_page_front.html>`__。

配置舞台坐标系
=======================================

对于舞台中的 Xformable 对象，USD 使用右手坐标系，但允许配置向上轴，可以是 +Y（回退值）或 +Z。可配置的向上轴在舞台级别指定，因此如果向上轴是 Y，舞台的 Z 轴将指向屏幕外，当查看具有 Z 向上轴的舞台时，舞台的 Y 轴将指向屏幕内。

可配置的向上轴让您使用以任一向上轴建模的几何体对象。请记住，由于向上轴在舞台根层的舞台元数据中声明，因此向上轴适用于舞台中的所有 Xformable 对象，包括任何 `引用 <#usdglossary-references>`_ 的几何体和资产。如果舞台中的所有对象都以相同的向上轴建模，您只需确保舞台的向上轴设置适当。如果您的对象以 Y 或 Z 向上轴的混合建模，您可能需要为其中一些对象应用校正变换，以与您首选的舞台向上轴保持一致。

以下示例在舞台元数据中将向上轴设置为 Z。

.. code-block:: usda

    #usda 1.0
    (
        upAxis = "Z"
    )

有关向上轴的更多详细信息，请参阅 `编码舞台 UpAxis <https://openusd.org/release/api/group___usd_geom_up_axis__group.html>`__。

请注意，对于渲染器使用的 Camera 图元，*相机*始终在右手坐标系中查看场景，其中向上为 +Y，向右为 +X，向前 viewing 方向为 -Z。

.. _render_visibility:

理解渲染可见性
===============================

USD 在配置可成像图元在渲染输出中是否可见以及如果是，是否使用替代表示（如 DCC 工具使用的 Gprim 的低复杂度表示）进行渲染时提供多个选项。这些选项包括：

- 可见性属性：这控制可成像图元是否完全渲染，并优先于其他渲染可见性设置。
- 可成像用途：这描述了渲染图元的预期用途（例如，用于最终渲染、用于 DCC 工具中的快速视口渲染等），并且渲染器可以将其用作可见性过滤器。例如，DCC 工具可能选择仅渲染具有"proxy"用途的图元，并忽略用于最终渲染的"render"图元。

请注意，有一种更高级的方法可以在模型（而非图元）级别控制渲染可见性，使用 `绘制模式 <https://openusd.org/release/api/class_usd_geom_model_a_p_i.html#details>`__。由于此方法依赖于特定的生产模型工作流程，因此本文档中不讨论它。

此外，您可以指定渲染器在特定渲染通道中可见的图元集合。这在 :ref:`usdRender_using_renderpass_collections` 中讨论。

.. _visibility_attribute:

使用可见性属性
------------------------------

对于可成像 Gprim，使用 :usda:`visibility` 属性来控制图元及其后代图元在渲染结果中的可见性。这可以作为在 DCC 工具中显示或不显示图元的基本切换。与使用 :usda:`active` 属性停用图元不同，不可见的 Gprim 仍可用于检查、定位、定义体积等。与 :ref:`用途属性 <render_purpose>` 不同，设置可见性不会向渲染器传达任何更高级别的可见性用途。

可见性可以设置为 :usda:`invisible` 或 :usda:`inherited`（回退值）。没有设置可见性或可见性设置为 :usda:`inherited` 的子图元继承父可见性值（如果有）。在以下示例中，所有子图元将继承父可见性值，除了"cube23"，它显式将可见性设置为 :usda:`invisible`。

.. code-block:: usda

    def Xform "xform" 
    {
        def Cube "cube21"
        {
            # 从父级继承可见性
            token visibility = "inherited"
        }
    }

    def Xform "xform2"
    {
        token visibility = "inherited"

        def Cube "cube22"
        {
            # 未设置可见性，因此默认从父级继承可见性
        }
    }

    def Xform "xform3"
    {
        def Cube "cube23"
        {
            # 覆盖父级可见性
            token visibility = "invisible"
        }
    }

因为 :usda:`invisible` 可见性值沿命名空间强烈继承，所以设置为不可见的图元的子图元不能切换为可见。这可能与您习惯的不通过节点层次结构传播可见性设置的系统不同，也与可以在图元层次结构中多次打开和关闭可见性的系统不同。根据 Pixar 的经验，后一种"非修剪"可见性行为与 USD 允许多层意见覆盖的能力不能很好地交互。

请记住，:usda:`invisible` 可见性值有效地推翻其他更高级别的渲染可见性相关设置，如 :ref:`可成像用途 <render_purpose>`。例如，如果图元配置为通过 :usda:`purpose` 属性在 DCC 工具中使用代理表示，并且 DCC 工具设置为仅显示"proxy"图元，但图元也设置为不可见，则图元将不会在 DCC 工具中渲染。

可见性是可动画的，允许几何体子树在镜头的某些段中存在，而在其他段中不存在。Pixar 强烈建议使用动画可见性而不是像将对象比例更改为 0 之类的方法，因为这些方法可能会在渲染器中触发退化情况，也会影响运动模糊等的渲染结果。使用运动模糊渲染时，对象在快门打开时的可见性在整个快门间隔内保持不变，无论它在该间隔内的场景中是否可能改变值。

.. _render_purpose:

使用可成像用途
-----------------------

USD 为可成像图元提供一个名为*用途*的内置属性，它描述了图元可能被渲染的根本原因，从而可以用于控制渲染可见性。图元只能有一个用途，用途可以是以下之一：

- :usda:`default`：图元没有特殊的可成像用途，应在所有情况下渲染。如果未创作用途，这是回退值。
- :usda:`render`：图元表示应用于"最终质量"渲染的场景数据。
- :usda:`proxy`：图元应用于渲染轻量级渲染或交互式工具时。例如，图元可能是为在 DCC 工具的视口中显示而渲染到 Hydra Storm 的网格的低复杂度表示。
- :usda:`guide`：图元应用于交互式应用程序中的可查看指南。一个示例可能是在绑定角色时用作视觉辅助的样条线，在实际动画角色或为该角色进行最终渲染时不应可见。

渲染器将使用可成像图元的用途来确定如何渲染图元，还可能在收集要渲染的数据时过滤图元。例如，DCC 工具可能希望过滤掉 :usda:`render` 用途和可能的 :usda:`guide` 用途图元，以在视口中提供正确的用户体验。或者，离线渲染器可能遍历场景并过滤掉 :usda:`proxy` 和 :usda:`guide` 图元以进行最终渲染通道输出。有关如何在渲染时配置要使用的用途，请参阅 :ref:`usdRender_using_imageable_purpose`。

如果您只需要无条件控制特定可成像图元及其子图元在渲染中是否可见，则应使用 :ref:`可见性属性 <visibility_attribute>` 而不是可成像用途。

.. _render_purpose_inheritance:

用途继承
^^^^^^^^^^^^^^^^^^^

如果图元没有创作的用途但有可能有创作用途的祖先，则在渲染时继承祖先用途的规则如下。如果图元不是可成像的或没有关于其自身用途的创作意见，则它将继承具有创作用途意见的最近可成像祖先的用途。如果没有具有创作用途意见的可成像祖先，则图元使用其回退用途。

在以下示例中，用途在图元上定义如下：

- :usda:`</Root>` 不是可成像的，因此其用途属性被忽略，其有效用途为 :usda:`default`。
- :usda:`</Root/RenderXform>` 是可成像的，并具有 :usda:`render` 的创作用途，因此其有效用途为 :usda:`render`。
- :usda:`</Root/RenderXform/Prim>` 不是可成像的，因此其用途属性被忽略。
- :usda:`</Root/RenderXform/Prim/InheritXform>` 是可成像的，但没有创作用途。其有效用途为 :usda:`render`，从 :usda:`</Root/RenderXform>` 的创作用途继承。
- :usda:`</Root/RenderXform/Prim/GuideXform>` 是可成像的，并具有 :usda:`guide` 的创作用途，因此其有效用途为 :usda:`guide`。
- :usda:`</Root/Xform>` 是可成像的，但没有创作用途。它也没有具有创作用途的可成像祖先，因此其有效用途是 :usda:`default` 的回退值。

.. code-block:: usda

    def "Root" {
        token purpose = "proxy"
        def Xform "RenderXform" {
            token purpose = "render"
            def "Prim" {
                token purpose = "default"
                def Xform "InheritXform" {
                }
                def Xform "GuideXform" {
                    token purpose = "guide"
                }
            }
        }
        def Xform "Xform" {
        }
    }

将用途用于替身数据
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

用途 :usda:`render` 和 :usda:`proxy` 可以一起使用，将复杂模型划分为用于交互使用的轻量级代理表示和用于渲染的完全实现表示。如果图元创作有一对 :usda:`render` 和 :usda:`proxy` 用途图元，则可以在渲染图元上创作 :usda:`proxyPrim` 关系，以为 DCC 和管线工具编码该对应关系，尽管这完全是可选的，并且不会影响渲染。

以下简化示例显示了一个用途为 :usda:`render` 的 Mesh Gprim，将用于最终渲染，以及一个设置为 Mesh 图元代理的 Sphere Gprim，用于交互式渲染或 DCC 工具。

.. code-block:: usda

    def Mesh "renderMesh"
    {
        token purpose = "render"
        rel proxyPrim = </proxySphere>
        ...
    }

    def Sphere "proxySphere"
    {
        token purpose = "proxy"
        ...
    }

避免使用变体集而不是 :usda:`purpose` 和 :usda:`proxyPrim` 来在场景中定义代理替身。虽然变体确实提供了切换图元以满足不同渲染需求的机制，但以这种方式使用时它们有以下缺点。

- 变体选择更改组成的场景数据，而将渲染器切换为过滤特定用途则不会。理想情况下，需要控制渲染可见性的客户端或工具（和底层渲染器）应该负责实现可见性控制（使用用途），而无需更改场景数据。
- 如果使用变体集，则需要重新组合舞台的部分以更改为不同的运行时细节级别，这与多线程渲染的需求不能很好地交互，因为 :ref:`UsdStage <usdglossary-stage>` 在重新组合时不能从任何线程查询。

虽然变体集不应用于创建渲染代理替身，但变体集适合创建"工作流替身"，如模型的较轻权重绑定和几何体版本，用于布局/阻塞和动画工作流。在这些情况下，切换变体是适当的，因为它是用户的持久决定，影响的行为不仅仅是渲染。

理解内在和显式法线
============================================

对于 USD 中每个表面图元（例如，网格）上的每个点（可能还有 Curves 和 Points 图元），渲染器必须能够计算表面法线以执行其着色和照明计算。表面始终具有由表面拓扑及其方向定义的内蕴可计算法线，但也可以显式指定法线。在大多数情况下，您不需要为网格指定法线，因为默认情况下，USD 中的 Mesh 图元是 `OpenSubdiv <https://opensubdiv.org/docs/intro.html>`__ 兼容细分网格，自动计算表面法线。

USD 默认使用右手缠绕规则来计算法线，因此右手规则将确定法线是"面"还是"向外"法线。您可以选择在 Mesh 上将方向属性设置为"leftHanded"以使用左手缠绕规则。

.. code-block:: usda

    def Mesh "BasicMesh"
    {
        uniform token orientation = "leftHanded"
        ...面和顶点数据...
    }

如果您需要显式设置法线，请将 Mesh 设置为 :mono:`subdivisionScheme = "none"` 并根据需要提供法线。您可以为法线指定任何 primvar 插值模式，:usda:`vertex` 是默认和最常用的选择。

USD 提供两种指定法线的方式：使用 PrimvarsAPI 模式的 :usda:`primvars:normals` primvar 和使用 GeomPointBased 模式的 :usda:`normals` 属性。两种方法都将被渲染器以相同的方式使用，但推荐的方法是使用 :usda:`primvars:normals`，因为 primvar 形式支持将法线编码为索引数据，如 :ref:`使用 Primvars <working_with_primvars>` 中所述。请注意，如果 Gprim 使用两种方法指定法线，则将使用通过 :usda:`primvar:normals` 设置的法线。

以下示例使用 :usda:`primvars:normals` primvar 设置法线。

.. code-block:: usda

    def Mesh "Mesh" 
    {
        float3[] extent = [(-430, -145, 0), (430, 300, -30)]
        int[] faceVertexCounts = [4]
        int[] faceVertexIndices = [0, 1, 2, 3]
        point3f[] points = [(-430, -145, 0), (430, -145, 0), (430, 145, 0), (-430, 145, 0)]

        # 使多边形而不是细分网格
        uniform token subdivisionScheme = "none"

        normal3f[] primvars:normals = [(0, 0, 1), (0, 0, 1), (0, 0, 1), (0, 0, 1)] (
            interpolation = "vertex"
        )
    }

您的 Gprim 可能通过父图元变换、Xformable 变换操作或组合应用了不同的变换。渲染器负责确保正确转换计算或手动创建的法线。例如，任何给定 Gprim 的局部到世界变换在包含奇数个负比例时可以翻转其有效方向。可以使用局部到世界变换的（雅可比）行列式可靠地检测此条件：如果行列式小于零，则 Gprim 的方向已翻转，因此渲染器将在计算其表面法线时应用相反的手规则（或只是翻转计算的法线）以进行隐藏表面检测和照明计算。

*******************
使用灯光
*******************

USD 提供 UsdLux LightsAPI 模式，用于为图元添加灯光行为，以及内置的常见灯光类型，如 DistantLight、SphereLight 等。UsdLux 还提供额外的模式，如 ShadowAPI（用于配置阴影）和 ShapingAPI（用于配置灯光发射形状，如灯光锥和衰减），用于添加更复杂的灯光相关行为。

按照惯例，大多数具有主轴的灯光（CylinderLight 除外）沿 -Z 轴发射。区域灯光在 XY 平面中居中，直径为 1 个单位。

内置灯光类型是 Xformable 的，因此可以像往常一样应用变换运算符。建议仅对这些灯光使用平移和旋转，以避免给灯光采样和积分带来困难。灯光具有明确的属性来调整其大小。

LightAPI 模式可以应用于任何图元以添加灯光行为。为图元添加灯光行为的一个用例是创建任意形状的"网格灯光"光源。但是，并非所有渲染器都支持在每个 Gprim 类型（例如，Capsule）上使用 LightAPI，因此您应该考虑对网格灯光使用 MeshLightAPI 模式以获得更好的渲染器支持。

要使用 MeshLightAPI 或 LightAPI，请将所需的模式添加到您的图元并根据需要创作模式输入属性。以下示例将 MeshLightAPI 模式添加到 Mesh 图元。

.. code-block:: usda

    def Mesh "meshLight" (
        prepend apiSchemas = ["MeshLightAPI"]
    )
    {
        # 几何数据
        float3[] extent = [(-430, -145, 0), (430, 300, -30)]
        int[] faceVertexCounts = [4]
        int[] faceVertexIndices = [0, 1, 2, 3]
        point3f[] points = [(-430, -145, 0), (430, -145, 0), (430, 145, 0), (-430, 145, 0)]
        ....

        # LightAPI 
        color3f inputs:color = (1, 0.5, 0.5)
        float inputs:intensity = 300
        ....
    }

有关 LightAPI、MeshLightAPI 和常见灯光类型的更多详细信息，请参阅 `UsdLux 文档 <https://openusd.org/release/api/usd_lux_page_front.html>`__。

使用灯光链接过滤受灯光影响的对象
========================================================

您可能需要控制哪些几何体由特定灯光照明。为了支持这一点，USD 提供*灯光链接*，它使用 :usda:`collection:lightLink` :ref:`对象集合<collections_and_patterns>` 来指定哪些对象由灯光照明。默认情况下，集合的 :usda:`includeRoot` 设置为 true，表示灯光可能照亮所有对象。要仅照亮特定对象集，有两种选择。一种选择是修改集合路径以显式排除其他所有内容。另一种选择是将 includeRoot 设置为 false 并显式仅包含所需对象。这些是互补的方法，每种方法都可能根据场景和如何最好地表达灯光设置的意图而更可取。以下示例指定只有 :usda:`</World/characters>` 和 :usda:`</World/trees>` 对象受 CylinderLight 影响。

.. code-block:: usda

    def CylinderLight "CylinderLight" 
    {
        uniform bool collection:lightLink:includeRoot = 0
        prepend rel collection:lightLink:includes = [
            </World/characters>,
            </World/trees>,
        ]
        ....
    }

存在类似的集合 :usda:`collection:shadowLink`，用于指定哪些对象将从使用 ShadowAPI 模式的特定灯光投射阴影。

**********************
使用材质
**********************

在 USD 中，Material 图元描述场景中几何体的表面和体积属性。Material 图元是连接到网络中的 Shader 节点的容器。网络描述着色计算和数据流，它们的输出连接到并由其包含的 Material 图元描述。

几何体可以绑定到材质以订阅材质描述的"外观"。要添加材质绑定，必须将 MaterialBindingAPI 模式应用于图元。在以下示例中，Mesh 图元应用了 MaterialBindingAPI 模式，并通过 :usda:`material:binding` 关系绑定到 :usda:`</materials/MyMaterial>` Material 图元（本示例中未显示）。

.. code-block:: usda

    def Mesh "Mesh"
    (
        prepend apiSchemas = ["MaterialBindingAPI"]
    )
    {
        # ... 省略几何信息 ...

        # 材质绑定
        rel material:binding = </materials/MyMaterial>
    }

材质绑定沿图元命名空间继承，有两种形式：

- 直接绑定，其中图元直接命名（通过关系）
