======================
USD 术语和概念
======================

.. raw:: html

   <script>
      $(function() {
          // The old documentation site had anchors like #USDGlossary-APISchema,
          // but even if we specify explicit targets with the same name, Sphinx
          // will lower-case them in the generated HTML. So, for backwards
          // compatibility we try to transform any specified anchors.
          if (window.location.hash) {
              new_anchor = window.location.hash.toLowerCase().replace('/', '-')
              if ($(new_anchor).length) {
                  window.location.hash = new_anchor;
              }
          }
      });
   </script>

.. include:: rolesAndUtils.rst

.. include:: <isotech.txt>

USD 引入了相当多的术语和概念，其中一些不可避免地已经在其他上下文中具有不同的含义，因此在你完全熟悉之前，理解我们所有的文档和代码可能会相当令人生畏。本文档试图定义和解释 USD 文档其他部分中提到的所有主要概念和行为。

.. contents::
   :local:
   :class: fourcolumn

----

.. _usdglossary-active-inactive:

激活 / 非激活
*****************

*激活* 是 `图元 <#usdglossary-prim>`_ 的 `元数据 <#usdglossary-metadata>`_ /行为，它模拟从 `舞台 <#usdglossary-stage>`_ “非破坏性和可逆的图元删除”。图元默认是激活的，这意味着它们及其激活的子项将被 `组合 <#usdglossary-composition>`_ 并被 `舞台遍历 <#usdglossary-stagetraversal>`_ 访问。但是，通过调用 :usdcpp:`UsdPrim::SetActive(false) <UsdPrim::SetActive>` 使图元 *非激活*，我们可以防止图元本身被默认遍历访问，并且我们还可以防止图元的后代图元甚至在舞台上组合，这使得 *停用* 成为修剪不需要的场景描述以实现可扩展性和复杂性管理的有用工具。

在以下示例中，位于 `路径 <#usdglossary-path>`_ :sdfpath:`/Parent` 的图元已被停用，因此 :sdfpath:`/Parent/Child1` 和其他后代将不会被组合。但是，:sdfpath:`/Parent` 的 :usda:`active` 元数据可以在更强的层中被覆盖为 *true*，这将导致 :sdfpath:`/Parent/Child1` 等组合到舞台上。

.. code-block:: usda
   :caption: 停用图元的示例

   def Xform "Parent" (
       active = false
   )
   {
       def Mesh "Child1"
       {
       }
       # "Child1" 的其他同级 ...
   }

.. _usdglossary-animatedvalue:

动画值
**************

*动画值* 是随时间变化的 :ref:`属性 <usdglossary-attribute>` 值。您可以使用 :ref:`时间样本 <usdglossary-timesample>` 或 :ref:`样条数据 <usdglossary-spline>` 来创作用动画值，而不是（或除了）单个 :ref:`默认值 <usdglossary-defaultvalue>` 。特定 :ref:`时间码 <usdglossary-timecode>` 处的属性值将根据创作的动画值确定，必要时使用插值。

以下示例定义了一个 Sphere，其 :usda:`radius` 具有使用时间样本的动画值。

.. code-block:: usda

    def Sphere "SphereWithTimeSamples"
    {
        double radius.timeSamples = {
            1: 100,
            20: 500,
            50: 250
        }
    }

类似地，以下示例定义了一个 Sphere，其 :usda:`radius` 使用样条具有动画值。

.. code-block:: usda

    def Sphere "SphereWithSpline"
    {
        double radius.spline = {
            bezier,
            1: 10; pre (0, 0); post curve (5, 0.0125),
            30: 20; pre (10, -0.001); post curve (10, 0.001),
            60: 10; pre (5, -0.005); post curve (0, 0),
        }
    }

如 :ref:`属性 <usdglossary-attribute>` 中所述，属性可能同时具有创作的默认值和动画值。也可以在同一属性的同一规范级别上创作默认值、时间样本和样条数据，但是只有一个值源将用于评估，如 :ref:`值解析 <usdglossary-valueresolution>` 中所述。

.. _usdglossary-animationblock:

动画块
***************

*动画块* 阻止 :ref:`属性 <usdglossary-attribute>` 的任何 :ref:`动画值 <usdglossary-animatedvalue>`。这类似于 :ref:`属性块 <usdglossary-attributeblock>`，但只阻止动画值（ :ref:`时间样本 <usdglossary-timesample>` 和 :ref:`样条 <usdglossary-spline>` ）而 *不* 阻止 :ref:`默认值 <usdglossary-defaultvalue>`。当您想要阻止场景中较弱意见的动画值，但仍希望较弱层的默认值通过时，请使用动画块。例如，在 VFX 管线中，您可能有一个部门创作的具有动画值的资产，另一个部门需要阻止这些动画值，但仍需要创作的默认值。

在以下示例中，"BigBallWithoutAnimation" 阻止了从 "BigBall" 引用的 :usda:`radius` 的动画值，导致 :usda:`radius` 的值解析为 "BigBall" 的默认值（100）。

.. code-block:: usda

    def Sphere "BigBall"
    {
        double radius = 100
        double radius.timeSamples = {
            1: 100,
            24: 500,
        }
    }

    def "BigBallWithoutAnimation" (
        references = </BigBall>
    )
    {
        double radius = AnimationBlock
    }

如果在上述示例中使用属性块而不是动画块，则 "BigBall" 的默认值也将被阻止，并且该值将解析为 :usda:`radius` 的 :ref:`模式回退值 <usdglossary-fallback>`。

.. note:: 

  您只能使用动画块来完全阻止属性的动画值。您不能在单个时间样本或样条结点上使用动画块，这与支持此功能的属性块不同。

.. _usdglossary-apischema:

API 模式
**********

API 模式是图元 `模式 <#usdglossary-schema>`_，用作创作和提取一组相关数据的接口或 *API*，并且 *可能* 还有助于 `图元的定义 <#usdglossary-primdefinition>`_。就 USD 对象模型而言，API 模式是从 :usdcpp:`UsdAPISchemaBase` 派生但 **不** 从其子类 :usdcpp:`UsdTyped` 派生的模式。这意味着 :usdcpp:`UsdPrim::IsA<UsdModelAPI>() <UsdPrim::IsA>` 永远不会返回 true。与类型化的"is a"模式相反，将 API 模式视为"has a"模式。API 模式有三种类型：**非应用、单次应用和多次应用。**

* **非应用 API 模式**

  非应用 API 模式在某种意义上是"最弱"的 API 模式，因为它们 **所有** 提供的只是用于设置和获取一些相关属性和/或元数据的 API，并且不以任何方式有助于图元的类型或定义。:usdcpp:`UsdModelAPI` 是非应用模式的示例，其目的是与一些与模型和资产相关的图元元数据进行交互；无法判断 :usdcpp:`UsdModelAPI` 是否 *存在* 于图元上——而是简单地使用其方法来查询特定方面。

  .. code-block:: python

     Usd.ModelAPI(prim).SetKind(Kind.Tokens.subcomponent)

  人们还可以创建非应用模式来与存在于某些其他类型化模式上的一些相关（出于您的目的）属性进行交互，这可能允许更简洁的编码模式。

* **单次和多次应用模式**

  应用模式会记录在图元的 :usda:`apiSchemas` 元数据中，这使它们能够有助于图元的定义，添加内置属性，并使用 :cpp:`UsdPrim::HasAPI<UsdShadeMaterialBindingAPI>()` 提交存在查询。最常见的 API 模式类型是 **单次应用**，应在使用模式的创作 API 之前应用。也就是说，当我们在创作 *类型化* 模式时，我们通常在定义图元时 **分配类型**，然后使用模式来创作数据，如：
  
  .. code-block:: python

     mesh = UsdGeom.Mesh.Define(stage, path)
     mesh.CreateSubdivisionSchemeAttr().Set(UsdGeom.Tokens.bilinear)

  对于应用 API 模式，我们改为在使用模式创作数据之前 **将类型应用于现有图元**，如：

  .. code-block:: python

     bindingAPI = UsdShade.MaterialBindingAPI.Apply(prim)
     bindingAPI.Bind(materialPrim)

  **多次应用模式** 可以多次应用于图元，需要"实例名称"来区分一个应用与另一个应用——实例名称将成为模式的属性将在其中创作的命名空间的一部分。:usdcpp:`UsdCollectionAPI` 是多次应用模式的示例，:usdcpp:`UsdShadeMaterialBindingAPI` 使用它将材质分配给图元的 *集合*，允许多个集合位于单个图元上。

当您有一组相关属性、元数据和可能的关联行为可能需要应用于 **多种不同类型的图元** 时，选择创建应用 API 模式。例如，如果您的管线有一组三个属性要创作到每个 `gprim <#usdglossary-gprim>`_ 上，并且您希望拥有一个强大的模式来创作和提取这些属性，您可以为它们创建一个应用 API 模式。为什么不改为子类化 `类型化 <#usdglossary-isaschema>`_ :usdcpp:`UsdGeomGprim` 模式并在那里添加属性？因为您将需要重新定义所有从 Gprim 派生的模式类，从而阻止您利用内置 DCC 对 :usdcpp:`UsdGeomGprim` 派生类的支持。API 模式提供"混入"数据组织。

可以使用 `USD 模式生成工具 <api/_usd__page__generating_schemas.html>`_ 生成 API 模式，并用自定义方法扩展，就像类型化模式一样。即使对于没有内置属性的非应用 API 模式，我们也使用模式生成以确保一致性。

.. _usdglossary-assembly:

装配体 (Assembly)
********

在 USD 中，装配体是 `模型 <#usdglossary-model>`_ 的一种 `种类 <#usdglossary-kind>`_ 。装配体是 `组 <#usdglossary-group>`_ 模型，即将其他模型聚合为有意义集合的模型。装配体可能主要由对其他模型的引用组成，并且它们本身可以是已发布的资产。

.. code-block:: usda
   :caption: 在场景描述中声明的"装配体"资产

   def Xform "Forest_set" (
       kind = "assembly"
   )
   {
       # 可能深层命名空间层次结构的图元，引用其他资产
   }

**另见：** `模型层次结构 <#usdglossary-modelhierarchy>`_

.. _usdglossary-asset:

资产 (Asset)
*****

*资产 (Asset)* 是内容生产管线中相当常见的组织概念。在 USD 的最通用术语中，资产是可以通过字符串标识符识别和定位（通过 `资产解析 <#usdglossary-assetresolution>`_ ）的东西。为了促进资产依赖分析等操作，USD 定义了专门的字符串类型 `asset <api/_usd__page__datatypes.html>`__ ，以便可以快速且稳健地识别引用资产的所有元数据和属性。在内容管线中，资产有时是单个文件（例如 UV 纹理），或者是由锚定单个文件的文件集合组成，该文件又引用其他文件。资产的一个非定义但重要的质量是它们通常已发布并进行版本控制。作为资产管理和组合场景分析的辅助，USD 提供了 `AssetInfo <#usdglossary-assetinfo>`_ 模式。文本:filename:`.usda` 格式对资产值字符串使用特殊语法，使其易于与普通字符串区分开来，使用"@"符号而不是引号来分隔它们的值，或者如果资产路径本身包含"@"字符，则使用"@@@"作为分隔符。如果资产路径必须包含字符串"@@@"，则应对其进行单次转义，如"\\@@@"。有关两种形式的示例，请参阅 `AssetInfo <#usdglossary-assetinfo>`_。

.. _usdglossary-assetinfo:

资产信息 (AssetInfo)
*********

*资产信息 (AssetInfo)* 是可以应用于任何 `UsdPrim <#usdglossary-prim>`_ 或 `UsdProperty <#usdglossary-property>`_ 的元数据字典，以传达资产识别和管理相关信息。通常， `UsdStage <#usdglossary-stage>`_ 通过 `组合弧 <#usdglossary-compositionarcs>`_ 引入许多资产。然而，在与舞台上的图元和属性交互时，弧的存在和位置以及它们目标的资产身份，根据设计，作为实现细节相当深地隐藏。我们确实提供了低级工具来检查每个图元的逐个弧 `索引 <#usdglossary-index>`_ ，但仅从弧结构重建意图和资产身份可能很困难。**AssetInfo** 提供了一种机制来识别和定位在组合（甚至 `舞台扁平化 <#usdglossary-flatten>`_ ）后仍然存在的资产，以允许客户端发现引入资产的 `命名空间位置 <#usdglossary-namespace>`_ ，以及通常如何构造对资产的引用。

.. note:: 
   USD 文件中创作的 :usda:`assetInfo` 是供客户端应用程序使用的建议性数据。**在舞台加载/组合期间，USD 核心不会以任何方式咨询或消耗它。**

:usdcpp:`AssetInfo 字典 <UsdObject::GetAssetInfo>` 可以包含客户端或管线认为有用的任何字段，但提升四个核心字段，每个字段都有直接的 API：

    * **identifier** (:usda:`asset`)
      
      提供用于通过组合弧定位资产的资产标识符。

    * **name** (:usda:`string`)

      提供资产的名称，例如在资产数据库查询中将如何识别它。

    * **payloadAssetDependencies** (:usda:`asset[]`)

      提供动态资产依赖分析的重大优化。如果您的资产构建/发布过程可以在发布时预先计算资产的有效负载中包含的外部资产依赖项，那么镜头/渲染时依赖分析（用于资产隔离）就不需要加载有效负载。

    * **version** (:usda:`string`)

      提供已/将定位的资产的版本。在某些管线中，将资产的修订控制版本注入已发布的资产本身可能是有意义的。在其他管线中，版本在外部数据库中跟踪，因此当我们添加对资产的引用时，必须在引用上下文中添加版本 assetInfo。

上面说明 `装配体 <#usdglossary-assembly>`_ 的示例的延续：

.. code-block:: usda
   :caption: 已发布装配体资产上的 AssetInfo

   def Xform "Forest_set" (
       assetInfo = {
           asset identifier = @Forest_set/usd/Forest_set.usd@
           string name = "Forest_set"
       }
       kind = "assembly"
   )
   {
       # 嵌入'@'的资产示例，因此必须使用"@@@"形式分隔
       asset primvars:texture = @@@body_decal.exr@v3@@@
   }

.. _usdglossary-assetresolution:

资产解析
****************

*资产解析* 是将 `资产路径 <#usdglossary-asset>`_ 转换为可消费资源位置的过程。USD 为资产解析提供了一个插件点，即 :cpp:`ArResolver` 接口，客户端可以实现该接口来解析在 USD 场景中发现的资产，使用他们需要的任何逻辑和外部输入。此插件还允许客户端向 USD 提供资产的数据，而无需将数据获取到磁盘。

如果没有可用的资产解析器插件，USD 将回退到默认解析器实现，该实现使用搜索路径来定位通过相对路径引用的资产。请参阅 `引用 <#usdglossary-references>`_ 的示例。

.. _usdglossary-attribute:

属性
*********

*属性* 是大多数 USD 场景中创作的最常见类型的 `属性 <#usdglossary-property>`_ 。属性可以采用 USD 提供的合法 `属性 typeName <api/_usd__page__datatypes.html>`_ 中的一种，并且可以同时具有 `默认值 <#usdglossary-defaultvalue>`_ **和** :ref:`动画值 <usdglossary-animatedvalue>`。在任何给定 `时间码 <#usdglossary-timecode>`_ 处 `解析 <#usdglossary-valueresolution>`_ 属性将产生单个值或无值。属性根据"最强获胜"规则解析，因此任何给定属性的所有值都将从提供 **要么** 默认值 **要么** 动画值的最强 `PrimSpec <#usdglossary-primspec>`_ 中获取。请注意，在存在创作的 `值剪辑 <#usdglossary-valueclips>`_ 的情况下，这个简单规则有些复杂。人们通过 :usdcpp:`UsdAttribute` API 与属性交互。

一个简单示例，展示在同一 primSpec 中具有创作的默认值和动画值（使用两个时间样本）的属性：

.. code-block:: usda
   :caption: 具有默认值和时间样本的属性

   def Sphere "BigBall" 
   {
       double radius = 100
       double radius.timeSamples = {
           1: 100,
           24: 500,
       }
   }   

.. _usdglossary-attributeblock:

属性块
***************

类似于 `图元可以通过组合覆盖意见停用 <#usdglossary-active-inactive>`_ 的方式，属性产生的值可以通过 :usda:`None` 的覆盖意见 **阻止** ，可以使用 :usdcpp:`UsdAttribute::Block() <UsdAttribute::Block>` 创作。块本身当然可以被更强的意见覆盖。以下示例扩展了前面的属性示例，添加了一个 :usda:`DefaultBall` 图元，该图元阻止了它从 :usda:`BigBall` 引用的 :usda:`radius` 的值，导致 :usda:`radius` 的值在 :cpp:`UsdTimeCode` :mono:`t` 处解析回 `其回退值 <#usdglossary-fallback>`_ （任何没有回退值的阻止属性在我们调用 :usdcpp:`UsdAttribute::Get() <UsdAttribute::Get>` 时将报告它没有值）：

.. code-block:: usda
   :caption: :usda:`DefaultBall` **阻止** 从 :usda:`BigBall` 引用的 radius 值

   def Sphere "BigBall" 
   {
       double radius = 100
       double radius.timeSamples = {
           1: 100,
           24: 500,
       }
   }
   
   def "DefaultBall" (
       references = </BigBall>
   )
   {
       double radius = None
   }

除了完全阻止属性的值外，还可以通过阻止单个时间样本来单独阻止子时间范围。考虑以下示例：

**示例 1：**

.. code-block:: usda

   def Sphere "BigBall"
   { 
       double radius.timeSamples = { 
           101: 12, 
           102: None, 
       } 
   }

对于 :usda:`BigBall` 上的属性 :usda:`radius`：

  * :python:`Usd.Attribute.Get(t)` 将为 (-|infin|, 102) 中的 :python:`Usd.TimeCode` :mono:`t` 返回 12。

  * :python:`Usd.Attribute.Get(t)` 将为 [102, |infin|) 中的 :python:`Usd.TimeCode` :mono:`t` 返回 :mono:`None`。

**示例 2：**

.. code-block:: usda

   def Sphere "BigBall"
   { 
       double radius.timeSamples = { 
           101: None, 
           102: 12, 
       } 
   }

对于 :usda:`BigBall` 上的属性 :usda:`radius`：

  * :python:`Usd.Attribute.Get(t)` 将为 (-|infin|, 101) 中的 :python:`Usd.TimeCode` :mono:`t` 返回 :mono:`None`。

  * :python:`Usd.Attribute.Get(t)` 将为 [101, |infin|) 中的 :python:`Usd.TimeCode` :mono:`t` 返回 12。
