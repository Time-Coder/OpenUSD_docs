==============================
USD 常见问题解答
==============================

.. include:: rolesAndUtils.rst

.. contents:: :local:
   :depth: 2

一般问题
=================

什么是 USD？我为什么要使用它？
####################################

USD 代表"通用场景描述"（Universal Scene Description）。它是一个用于编码可扩展、分层组织、静态和时间采样数据的系统，主要目的是在协作的数字内容创作应用程序之间交换和增强数据。USD 还提供了一组丰富的组合运算符，包括资产和文件引用以及变体，让消费者能够将多个资产聚合到单个场景图中，同时仍然允许稀疏覆盖。

有关 USD 是什么（以及不是什么）的更详细讨论，请参阅 USD 文档的 `概述和目的 <api/_usd__overview_and_purpose.html>`_ 部分。

支持哪些编程语言？
#########################################

USD 由一组 C++ 库组成，并提供 Python 绑定用于脚本编写。

USD 不只是另一种文件格式吗？
###################################

不。虽然 USD 确实提供交换服务（详见下文），但其主要功能是将分布在许多文件（或其他数据源）中、采用许多不同格式（可通过用户插件扩展）的场景描述组合在一起，以呈现数据的单一分层场景图视图。这个:ref:`高性能场景图 <glossary:Stage>` 使 USD 能够独立成为**一个用于实时、协作风景构建的平台。**

VFX 行业中众所周知的交换文件格式，如 `OBJ <https://www.loc.gov/preservation/digital/formats/fdd/fdd000507.shtml>`_ 、`FBX <https://en.wikipedia.org/wiki/FBX>`_ 和 `Alembic <https://www.alembic.io/>`_ ，主要处理平面/缓存几何体的交换，没有组装资产或直接编辑数据的功能。USD *确实* 扮演"交换文件格式"的角色，比以前的公共努力更全面，因为它不仅交换几何体，还交换着色/材质、灯光、渲染、线性混合蒙皮和混合形状动画、刚体物理，并且可以沿多个轴扩展。

**但 USD 拥有将其与交换文件格式区分开来的关键特性：其组合引擎和高性能场景图。** USD 的原生文件格式编码:ref:`组合弧 <glossary:Composition Arcs>` ，将小（或大）场景组件编织成装配体、环境和完整场景，其中每个"基础"资产都可以在实例和场景之间高效共享，并凭借 USD 的许多非破坏性编辑功能保持其完整性。USD 的许多插件点，包括`可自定义的资产解析行为 <api/ar_page_front.html>`_ 、添加新模式和相关成像行为的能力，以及教导 USD 如何读取其他文件格式的能力，为将 USD 适配到现有管线和基础设施中提供了强大的能力。

皮克斯继续专注于 USD :ref:`实时场景图 <glossary:Stage>` 的可扩展性和性能，该场景图呈现场景中资产编码的所有引用、分层、变化和其他*弧*的"组合视图"。但是，除了提供对场景中包含的所有数据的高效、按需访问外，场景图还是*交互式的*，允许破坏性和非破坏性场景编辑，**具有旨在促进多用户协作的功能。** 这些功能与位于 USD 场景图之上并包含在 USD 发行版中的现代 :ref:`Hydra <glossary:Hydra>` 渲染架构相结合，吸引了越来越多的软件供应商将 USD 以其"实时"能力作为用户体验的组成部分，而不仅仅是作为交换格式。


那么 USD 支持哪些文件格式？
######################################

开箱即用，USD 支持以下三种文件格式：

  +--------------------------------+--------------------------------+
  | 扩展名                         | 内容                           |
  +================================+================================+
  | :filename:`.usda`              | 人类可读的 UTF-8 文本          |
  +--------------------------------+--------------------------------+
  | :filename:`.usdc`              | 随机访问"Crate"二进制          |
  +--------------------------------+--------------------------------+
  | :filename:`.usd`               | 以上任一                       |
  +--------------------------------+--------------------------------+

它还包括提供支持读写 :doc:`Alembic <plugins_alembic>` 文件和读取 `MaterialX 文件 <http://www.materialx.org/>`_ 的插件。开发人员可以通过编写将该格式中的数据转换为 USD 场景图的插件来扩展 USD 以读写其他文件格式。

我的 :filename:`.usd` 文件是什么文件格式？
#############################################

如上表所示，使用普通 :filename:`.usd` 扩展名创建的 USD 文件可以是二进制支持的:ref:`Crate <glossary:Crate File Format>` 文件或文本文件。这在某些情况下可能是有利的；例如，如果一个人有包含对普通 :filename:`.usd` 资产的引用的 USD 文件，则可以在不更改引用它们的源的情况下在这些资产之间转换二进制和文本。

在创作 USD 时，可以使用 :usdcpp:`FileFormatArguments` 指定 :filename:`.usd` 扩展名的底层格式或编码，如在 :usdcpp:`SdfLayer::CreateNew` 或 :usdcpp:`SdfLayer::Export` 中观察到的那样。

开发人员还可以使用 :envvar:`USD_DEFAULT_FILE_FORMAT` 环境变量来控制默认底层格式。当未通过 :usdcpp:`FileFormatArguments` 明确指定底层格式时，将使用环境变量。:envvar:`USD_DEFAULT_FILE_FORMAT` 环境变量的有效值及其行为详述如下：

  +--------------------------------+--------------------------------+
  | USD_DEFAULT_FILE_FORMAT 值     | 使用的 :filename:`.usd` 编码   |
  +================================+================================+
  | <未设置>                       | 随机访问"Crate"二进制          |
  +--------------------------------+--------------------------------+
  | usdc                           | 随机访问"Crate"二进制          |
  +--------------------------------+--------------------------------+
  | usda                           | 人类可读的 UTF-8 文本          |
  +--------------------------------+--------------------------------+

:filename:`.usda` 支持什么字符编码？
#######################################################

:filename:`.usda` 文件格式将文本编码为 UTF-8。

从 24.03 版本开始，USD 将 UTF-8 支持扩展到路径和元数据标识符。

USD 不强制或应用 Unicode 规范化。例如，München 中的第二个字母可以用单个代码点（ü 的代码点）或两个代码点（带分音符修饰符的 u）在 UTF-8 中表示——对 USD 而言，München 的这两种表示是不同的。虽然 USD 不强制规范化形式，但在创建新令牌和路径时首选 Unicode"规范化形式 C"（NFC）。

有关在 `.usda` 文件中使用 UTF-8 编码内容的最佳实践的更多详细信息，请参阅 `USD 中的 Unicode <api/_usd__page__u_t_f_8.html>`__ 。

如何在二进制和文本之间转换 USD 文件？
####################################################

:ref:`usdcat <toolset:usdcat>` 可用于在文件格式之间转换文件。对于普通的 :filename:`.usd` 文件，您可以使用 :option:`--usdFormat` 选项更改它们。

.. note::

  虽然您可以指定 :option:`--usdFormat usdc` ，但这不是必需的，因为 :option:`--out file.usd` 参数默认会选择 usdc 格式。

.. code-block:: sh

   $ usdcat file.usd --out file.usd --usdFormat usda

或者，可以直接使用显式文件扩展名（如 :filename:`usda` 和 :filename:`usdc` ）转换文件。

.. code-block:: sh

   $ usdcat file.usd --out file.usdc

有关 USD 文件格式的更多信息，请参阅 :doc:`tut_converting_between_layer_formats`。

支持哪些数据类型？
##############################

有关支持的数据类型的完整列表，请参阅 USD 文档的 `场景描述的基本数据类型 <api/_usd__page__datatypes.html>`_ 部分。USD **不**支持通过插件添加新的基本数据类型。

USD 文件是什么样子的？
###############################

这是一个使用引用、继承和变体的示例。这是由原生文本文件格式生成的表示，其扩展名为 :filename:`.usda`。

.. code-block:: usda
   :caption: solarSystem.usda

   #usda 1.0
   
   class "_class_Planet"
   {
       bool has_life = False
   }
   
   def Xform "SolarSystem"
   {
       def "Earth" (
           references = @./planet.usda@</Planet>
       )
       {
           bool has_life = True
           string color = "blue"
       }
   
       def "Mars" (
           references = @./planet.usda@</Planet>
       )
       {
           string color = "red"
       }
   
       def "Saturn" (
           references = @./planet.usda@</Planet>
           variants = {
               string rings = "with_rings"
           }
       )
       {
           string color = "beige"
       }
   }

.. code-block:: usda
   :caption: planet.usda

   #usda 1.0
   
   class "_class_Planet"
   {
   }
   
   def Sphere "Planet" (
       inherits = </_class_Planet>
       kind = "model"
       variantSets = "rings"
       variants = {
           string rings = "none"
       }
   )
   {
       variantSet "rings" = {
           "none" {
               bool has_rings = False
           }
           "with_rings" {
               bool has_rings = True
           } 
       }
        
   }

此示例纯粹是说明性的。它没有使用 USD 提供的所有组合运算符，不应 necessarily 被视为资产应如何结构的模型。不同的用户有不同的需求；USD 仅提供数据编码和组合运算符，让用户决定如何最好地构建他们的资产。

:doc:`tut_usd_tutorials` 页面包含更多示例，以及如何使用提供的 API 构建这些示例的演示。

场景描述和组合的微妙方面
====================================================

我有一些想要组合的层：我应该使用 SubLayers 还是 References？
###########################################################################

如果您有两个或多个想要组合的层，以便它们以特定顺序覆盖，您有两个简单的选项：:ref:`子层 <glossary:SubLayers>` 和:ref:`引用 <glossary:References>` 。您应该选择哪一个取决于层的内容以及您需要对生成的组合做什么。

**如果满足您的要求，请优先使用子层化而不是引用。**

子层化具有以下优势：

    * 子层化是最简单的 :ref:`组合弧 <glossary:Composition Arcs>` ，并产生最紧凑的运行时数据结构和高效的:ref:`值解析 <glossary:Value Resolution>` 。

    * 通过子层化组合的层可以轻松参与 :usdcpp:`UsdStage 层静音 <UsdStage::MuteLayer>` 。

    * 通过 :ref:`编辑目标 <glossary:EditTarget>` 选择要编辑的层对于通过子层化组合的层来说最直接。

**什么要求可能使 SubLayering 不合适？**

    * 如果您需要组合的层不共享相同的命名空间，子层化将简单地"叠加"不同的命名空间，而不可能重命名命名空间的部分。相比之下，引用允许您将特定图元重新映射到不同的命名空间。例如，文件 :filename:`Bob.usd` 中的图元 :sdfpath:`/Bob` 可以在引用到文件 :filename:`lineup.usd` 中的图元 :sdfpath:`/Characters/Bob_1` 时*重命名*为 :sdfpath:`/Bob_1` 。

       ..

    * 与第一点相关，如果您的一个或多个层包含您不想在生成的组合中"暴露"的根图元，引用提供了一种方法：因为每次添加引用时都 targeting 层中的特定图元，您可以只挑选出您在组合结果中想要/需要的图元。您可以添加任意数量的引用（即使在同一图元上），targeting 同一层中的不同图元——甚至 targeting 您正在添加引用的同一层中的图元。

       ..

    * 如果您想添加:ref:`变体集 <glossary:VariantSet>` 来覆盖组合的结果，您需要将结果引用在一起而不是子层化它们——或者在混合中添加另一个层，以便您可以在子层栈的根层中引用。这是因为您 SubLayer 的层中的数据构成了:ref:`LIVERPS 强度排序 <usdglossary-livrpsstrengthordering>` 中的 **L** ，而来自 VariantSets 的意见构成 **V** ，因此在 VariantSets 中定义的任何内容都将比子层中的数据*弱*。由此延伸，如果您想将几个层组合到现有文件 :filename:`root.usd` 中，如果您将它们子层化到 :filename:`root.usd` 中，它们包含的直接意见将比 :filename:`root.usd` 中的任何 Inherits 或 VariantSet 意见更强，而如果您引用它们，它们的意见将比任何 Inherits 或 VariantSets 弱。

当底层图元移动到场景图中的不同位置时，"overs"会发生什么？
######################################################################################################

USD 允许对通过各种组合运算符带入场景图的资产进行稀疏覆盖。这些覆盖被称为"overs"。例如，考虑以下涉及子层的示例：

.. code-block::usda
   :caption: shot.usda

   #usda 1.0
   (
       subLayers = [
            @sequence.usda@            
       ]
   )
   
   over "World"
   {
       over "Sets"
       {
           over "Bookshelf"
           {
               over "Book_1"
               {
                   string name = "Wall-E"
               }
           }
       } 
   }

.. code-block:: usda
   :caption: sequence.usda

   #usda 1.0
   
   def Xform "World"
   {
       def Xform "Sets"
       {
           def Xform "Bookshelf"
           {
               def Xform "Book_1"
               {
                   string name = "Toy Story"
               }
           }
   
           def Xform "Desk"
           {
           }
       }
   }

在此示例中，:filename:`sequence.usda` 中定义的书的标题为"Toy Story"。然而，该层通过子层语句带入 shot.usda，书的标题被覆盖为"Wall-E"。问题是：如果独立处理 :filename:`sequence.usda` 的用户将 :mono:`Book_1` 移动到 :mono:`Desk` ，或者如果 :mono:`Book_1` 重命名为 :mono:`Video_1` ，会发生什么？在这种情况下，:filename:`shot.usda` 中的"over"将被"孤立"，在组合和评估 :filename:`shot.usda` 中的 :sdfpath:`/World/Sets/Desk/Book_1` 时被忽略。处理 :filename:`sequence.usda` 的用户有责任确保 :filename:`shot.usda` 得到更新以避免此问题。

何时可以删除引用（或其他可删除的东西）？
###########################################################

USD 允许多种类型的数据（包括:ref:`组合弧 <glossary:Composition Arcs>` ）进行:ref:`列表编辑 <glossary:List Editing>` ，即在强层中从在较弱层中构建的列表中 prepend、append 和 delete 元素。除了:ref:`子层 <glossary:SubLayers>` 之外的所有组合弧，您还可以列表编辑:ref:`关系 <glossary:Relationship>` 、:ref:`属性连接 <glossary:Attribute Connection>` 以及在 :filename:`plugInfo.json` 文件中声明的自定义字符串、令牌和整数元数据。对于任何*可以*列表编辑的数据类型，在可以托管数据的任何站点（任何层中的任何路径）放置 **delete** 运算符在语法上是合法的且在语义上是有意义的。**效果**删除将产生的影响取决于数据的类型，对于三类数据中的每一类都不同。

列表编辑的字符串、令牌和整数元数据
*******************************************

自定义、列表编辑的元数据是最简单的情况。可以从组合图中的任何地方从列表（实际上是*有序集*，因为 USD 中的列表编辑会对多次添加的项目去重）中删除项目。

列表编辑的关系和连接
*****************************************

与自定义、列表编辑的元数据类似，:ref:`关系 <glossary:Relationship>` 和:ref:`连接 <glossary:Connection>` 目标可以在组合图中的任何地方删除（和添加！）。然而，由于大多数创作发生在组合:ref:`UsdStage <glossary:Stage>` 的根:ref:`层栈 <glossary:LayerStack>` 中，我们规定当您删除关系或连接目标时，您指定的是**不是**原始创作的路径，而是路径到根 layerStack 的转换。这是因为 USD 作为"组合场景"一部分提供的关键行为之一是确保所有路径都以您打开的舞台的最终命名空间呈现给您；有关示例，请参阅:ref:`路径转换 <glossary:Path Translation>` ，其中包括删除跨两级引用定义的关系目标。

列表编辑的组合弧
****************************

有意义地删除组合弧施加了一些限制，因为 USD 组合中*封装*的核心方面。封装意味着每当您在图元上使用引用、重定位、负载、继承、variantSet 或 specializes 弧时，**编织到组合中的结果是 stronger layers 不可变的**——值可以被覆盖，对象可以添加，但弧目标的"内部引用结构"不能更改。这很重要，原因有几个：

    * 它使:ref:`LIVERPS 组合算法 <usdglossary-livrpsstrengthordering>` 可解释且（更容易）理解，因为它是正确递归的。

    * 它实现了更高效的组合引擎实现，因为它允许大量共享组合（子）结果

    * 它保留了内部引用结构的强度排序——我们将在下面更多地解释这一点。

因此，有意义地删除组合弧的规则是，您只能删除在同一 layerStack 中引入的弧，:ref:`如此处示例讨论的那样 <glossary:LayerStack>` 。这意味着您不能删除从另一引用 across 引入的引用。

组合封装有一个例外，我们确实允许更强的层控制跨弧的组合行为，即:ref:`变体选择 <glossary:VariantSet>` ，并且我们可以，经过一些准备工作，使用它们来*有效地*从 across 其他弧删除弧，尽管这样做可能会产生不良结果！USD 中 variantSets 的全部目的是能够在覆盖层中非破坏性地做出*选择*，这将"穿透组合封装"以指导应选择 and 组合 variantSet 的哪个变体，无论实际变体定义距离选择有多远（就遍历的组合弧而言）。

因此，在我们通常只是添加引用的上下文中，如果我们改为创建一个具有单个变体的 variantSet，并在变体上而不是在图元本身上添加引用，那么在 across 任意数量弧的更强引用上下文中，我们可以简单地添加并选择 variantSet 的另一个变体，并在那里添加不同的引用。由于 referenced asset *内部*不存在这样的变体，原始引用将不会被处理。

虽然这"有效"，但它创建了一个在大多数情况下可能不理想的"强度反转"，这也是我们认为封装如此有价值的关键原因。您在外部引用上下文中添加的引用现在将比引入原始引用的上下文（和意见）更强，因此该上下文应用的任何覆盖将不再是覆盖——它们将成为"under rides"，因为它们更弱。如果您从用引用的组件模型构建环境的角度来考虑这个问题，您会看到在引用环境的镜头级别采用此技术的问题：环境使用变换覆盖放置每个对象。但这些覆盖现在将比镜头级别"换入"组件的默认变换更弱，因此其定位需要手动重新完成或从环境层恢复。这对于环境为每个待替换组件做出的所有覆盖都是如此。以下是此技术如何工作和不工作的（为了简洁而非常牵强的）示例。给定：

.. code-block:: usda
   :caption: assets.usd

   #usda 1.0
      
   def Xform "CubeModel"
   {
       custom int levelOfNesting = 0
      
       def Cube "Gprim"
       {
       }
   }
   
   def Xform "SphereModel"
   {
       custom int levelOfNesting = 0
   
       def Sphere "Gprim"
       {
       }
   }

然后我们可以构建一个装配体，在 variantSet 内装扮其中一个模型的实例：

.. code-block:: usda
   :caption: assembly.usd

   #usda 1.0
   (
       defaultPrim = "FlexibleSet"
   )
   
   def Xform "FlexibleSet"
   {
       def "Model_1" (
           prepend variantSets = "dressingVariant"
           variants = {
               string dressingVariant = "default"
           }
       )
       {
           variantSet "dressingVariant" = {
               "default" (
                   references = @assets.usd@</CubeModel>
               )
               {
               }
           }
   
           # 在 set 级别添加的任何内容的嵌套级别为 1
           custom int levelOfNesting = 1
       }
   }

最后，在镜头中，我们可以通过为 *dressingVariant* 添加新变体并在变体内添加新引用来替换 :mono:`Model_1` 处的装配体引用：

.. code-block:: usda
   :caption: shot.usd

   #usda 1.0
   (
       defaultPrim = "World"
   )
   
   def Xform "World"
   {
       def "ShapeFactory" (
           references = @assembly.usd@
       )
       {
           over "Model_1" (
               prepend variantSets = "dressingVariant"
               variants = {
                   string dressingVariant = "shotOverride_1"
               }
           )
           {
               variantSet "dressingVariant" = {
                   "shotOverride_1" (
                       references = @assets.usd@</SphereModel>
                   )
                   {
                   }
               }
           }
       }
   }

如果有人在 :program:`usdview` 的组合检查器中检查 :filename:`shot.usd` ，他们将不会在 :sdfpath:`/World/ShapeFactory/Model_1` 的:ref:`索引 <glossary:Index>` 中找到来自 :filename:`assets.usd` 的 :sdfpath:`/CubeModel` 的任何痕迹，因此我们*确实*成功地从 across 引用替换了它。然而，在组合舞台上，:sdfpath:`/World/ShapeFactory/Model_1.levelOfNesting` 的值已重置为零，这是不直观的且几乎肯定是不理想的；值 1 仍然存在于特性的:ref:`特性栈 <glossary:PropertyStack>` 中，但它现在比来自引用的叶资产的值更弱。通过在元数据检查器中切换 *dressingVariant* 的选择，您可以看到 *levelOfNesting* 的值在零和一之间跳跃。

我们既不认可也不反对使用此构造，但只是想强调，在 warranted 使用时应谨慎对待。

"over"和"typeless def"有什么区别？
##############################################################

在很多 usd 文件中，我看到类似这样的内容：

.. code-block:: usda

   def "MyModel" (
       payload = @./MyModel_payload.usd@
   )
   {
   }

既然我们没有在这一层说明"MyModel"是什么类型的图元，为什么不只是

.. code-block:: usda

   over "MyModel"

**答案** ：当您 *def* 一个图元时，您向系统提供的信息比当您 *over* 一个图元时更多。

    * **def** 意味着"即使我可能没有在这一层声明类型化图元，但当 :usdcpp:`UsdStage` 完成组合时，我**期望**引用/分层场景描述已经提供了类型"（在示例中，类型 presumably 将由 *payload* 弧 targeting 的层提供。

    * **over** 意味着"如果某个引用层碰巧定义了这个图元，则将我包含的信息分层到它上面；但如果没有， just consider this information ancillary"

这种区别实际上在 Usd 核心中用于定义，例如，默认舞台遍历行为，因为 :usdcpp:`UsdPrim::GetChildren` 仅迭代图元的*已定义*子项（无论它们在舞台的当前视图中是否具有类型），跳过只是*over*的图元。

为什么我不能直接实例化叶网格图元？
###############################################

:ref:`USD 原生实例化 <glossary:Instancing>` 对什么"源场景描述"可以和不可以被实例化没有限制。UsdStage 完全可以拥有 targeting 单个、叶、源图元的实例，尽管由此产生的"隐式原型"将为空，因此从组合成本和数据共享的角度来看，这种实例化是没有意义的。也许最重要的是，从能够假设同一隐式原型的两个实例之间*任何*东西实际上相同或相似的角度来看，它也是没有意义的，因为您可以覆盖任何实例的**任何**特性或元数据——只有**隐式原型根下方**的图元受到保护，免于按原型被覆盖，而在这种情况下没有这样的图元。

我们的成像系统:ref:`Hydra <glossary:Hydra>` 非常关心这最后一个属性，或者说缺乏该属性。我们所知道的每个支持实例化的渲染器都要求网格（或其他 gprim）的基本几何属性在实例之间**必须不变**，因为我们试图共享 said geometry 的 tessellation 和存储/索引成本以实现可扩展性。因此，UsdImaging Hydra 场景委托对"有意义"的实例化施加了进一步的限制，并将任何"叶实例化 gprims"视为错误条件，我们会发出警告且不 imaging 任何内容。否则将迫使场景委托预先比较/哈希所有"相关"特性以创建"真正可实例化的实例"的桶，因为 Hydra 以显式形式将实例传递给渲染委托，否则将假定它看到的第一个实例的特征，丢弃其他实例中的任何变化，从而 potentially 丢失艺术意图，并产生非确定性结果。因此，我们认为最好将此视为错误条件，因为我们**不**想对场景委托施加完整的实例去重，并且"USD 哲学"的一部分是场景描述的消费者不应该关心特定意见来自组合图中的何处。

一些支持实例化的 DCC 使用"显式"、基于关系（或等效）的方案，在这种方案中（如 :cpp:`UsdGeomPointInstancer` ），单个 gprim 实例化不是问题，因为"覆盖"（通常是选择性的/限制性的）在与原型图元分开的图元上，因此覆盖易于识别。我们意识到在这种特定情况下，USD 的实例化模型乍一看可能不太用户友好，但我们希望我们的实例化机制是 USD 强大组合运算符的自然扩展，这提供了管线优势（例如能够通过简单的、非破坏性的编辑去实例化和重新实例化，而不丢失任何覆盖）和可扩展性优势（如词汇表条目中提到的，来自不同资产的实例可以在组装成聚合体或场景时"统一"并共享原型），而对皮克斯来说，现实是我们很少实例化单个 gprims，而是实例化整个模型或模型的部分。

构建和运行时问题
========================

如何使用 ``TF_DEBUG`` 机制？
########################################

``TF_DEBUG`` 机制是调试 USD 应用程序的强大工具。它允许您在运行时启用和禁用调试输出，并控制生成哪些调试输出。``TF_DEBUG`` 机制由环境变量 :envvar:``TF_DEBUG`` 控制。变量的值是空格分隔的调试类别列表。

在 OpenUSD 源代码中搜索 ``TF_DEBUG`` 宏可以发现所有可能的调试类别。

例如，搜索代码库，我们发现 ``HD_VARYING_STATE`` 是一个调试类别，可以启用它以打印 Hydra 图元的 varying state。

.. code-block:: cpp

  TF_DEBUG(HD_VARYING_STATE).Msg("New Varying State %s: %s\n", ...

我们可以通过设置 :envvar:``TF_DEBUG`` 以包含该类别来启用该调试输出：

.. code-block:: sh

  $ export TF_DEBUG="HD_VARYING_STATE"

支持简单的通配符，但仅在类别名称的末尾。例如，要启用来自 ``HD`` 类别的所有调试输出，您可以使用：

.. code-block:: sh

  $ export TF_DEBUG="HD*"

可以使用前导 `-` 字符抑制类别。此示例

.. code-block:: sh

  $ export TF_DEBUG="FOO_* BAR_* -BAR_VERY_NOISY HD_VARYING_STATE"

启用 ``FOO_`` 和 ``BAR_`` 类别中的所有内容，添加 ``HD_VARYING_STATE`` 并 specifically 禁用 ``BAR`` 类别中的 ``BAR_VERY_NOISY`` 。

也可以使用 ``TfDebug`` API 从 C++ 或 Python 代码控制调试输出；有关更多信息，请参阅头文件 :file:`pxr/base/tf/debug.h` 。

为什么 Python 找不到 USD 模块？
#####################################

如果在使用 USD 的 Python 绑定时收到如下错误消息：

.. code-block:: pycon

   Traceback (most recent call last):
     File "<stdin>", line 1, in <module>
   ImportError: No module named pxr

确保 :envvar:`PYTHONPATH` 环境变量包含包含 USD Python 模块的目录：

.. code-block:: sh

   $ export PYTHONPATH=$PYTHONPATH:<inst>/lib/python

其中 :file:`<inst>` 代表构建配置中设置的 :makevar:`CMAKE_INSTALL_PREFIX` 。有关更多信息，请参阅`高级构建配置 <https://github.com/PixarAnimationStudios/OpenUSD/blob/release/BUILDING.md>`_ 。

为什么没有构建此插件？
##################################

USD 发行版中包含的插件默认禁用。有关如何启用这些插件的说明，请参阅 `高级构建配置 <https://github.com/PixarAnimationStudios/OpenUSD/blob/release/BUILDING.md>`_ 。

为什么 OpenUSD 运行时无法识别 USD 文件格式？
##############################################################

如果您收到如下错误消息：

.. code-block:: sh

   ERROR: USD format not recognized: <filename>.usd

此问题的常见原因是未找到 USD 读取特定格式所需的插件。运行时在特定的一组目录中查找插件，这些目录通过设置 ``PXR_PLUGINPATH_NAME`` 变量揭示。以下示例显示了开发人员相应地进行调试。

.. code-block:: sh

  set PXR_PLUGINPATH_NAME=S:/dev/libs/OpenUSD/plugin/usd
  set TF_DEBUG=PLUG_INFO_SEARCH
  yourMain.exe

假设插件确实在该路径上，usd 文件将加载。请注意，hydra 插件可能存在于不同的位置，也必须通过环境变量指定该位置。

为什么我的应用在 Windows 上找不到 USD DLL 和插件？
#########################################################

如果在运行应用时收到类似"This program can't start because USD_AR.DLL is missing from your computer"或"Failed to load plugin 'usd': The specified module could not be found"的错误，这意味着在运行时无法找到 USD DLL 或 USD 插件。

解决此问题的一种方法是将 USD DLL 和 USD 插件安装在与可执行文件相同的目录中。例如，如果您构建了 ``MyCustomUSDTool.exe`` 并将其安装到 ``C:\MyPrograms\MyCustomUSDTool\`` 中，您的目录布局可能如下所示：

.. code-block:: text

  C:\MyPrograms\MyCustomUSDTool\MyCustomTool.exe
  C:\MyPrograms\MyCustomUSDTool\tbb.dll
  C:\MyPrograms\MyCustomUSDTool\usd_ar.dll
  C:\MyPrograms\MyCustomUSDTool\(...remaining USD DLLs...)
  C:\MyPrograms\MyCustomUSDTool\usd\plugInfo.json
  C:\MyPrograms\MyCustomUSDTool\usd\ar\resources\plugInfo.json
  C:\MyPrograms\MyCustomUSDTool\usd\(...remaining core USD plugin directories and files...)
  C:\MyPrograms\MyCustomUSDTool\usd\(...other non-core plugin directories as needed...)

另一种方法是将 DLL 和插件安装到添加到 Windows :envvar:`PATH` 环境变量的目录中。有关 Windows 如何在运行时搜索 DLL 的更多详细信息，请参阅`动态链接库搜索顺序 <https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order>`_ 。

如果您不希望安装大量 DLL，可以使用 :code:`PXR_BUILD_MONOLITHIC` cmake 标志构建单个整体 USD DLL。有关更多信息，请参阅`高级构建配置 <https://github.com/PixarAnimationStudios/OpenUSD/blob/release/BUILDING.md>`_ 。请注意，您仍然需要安装 USD 插件目录以及整体 USD DLL。
