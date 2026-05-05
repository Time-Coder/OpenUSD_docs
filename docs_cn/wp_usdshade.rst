============================
UsdShade 材质分配
============================

.. include:: rolesAndUtils.rst
.. include:: <isonum.txt>

.. note::
   此提案已实施。本文档仅作为历史参考，可能已过时。有关最新文档，请参阅
   `UsdShade 概述页面 <api/usd_shade_page_front.html>`_。

版权所有 |copy| 2017, Pixar Animation Studios, *版本 1.0*

.. contents:: :local:


背景
==========

在 2017 年夏季的 UsdShade 中，材质分配表示为单目标关系，该关系标识应绑定到锚定图元及其所有后代的材质，除非某个后代本身拥有直接材质分配，在这种情况下，其绑定将被视为比继承的绑定更强。"材质解析"本身更为细致，因为对特定渲染器真正重要的不是绑定的材质，而是渲染器理解的材质*输出*（有时称为*终端*或*端口*）：每个输出标识一个着色网络，不同的渲染器可能使用不同的着色网络。在下面的示例中，绑定到根图元 :sdfpath:`/Bob` 的材质 :sdfpath:`/PreviewMaterial` 可能只提供 :usda:`glslfx:surface` 输出，而后代 Mesh 图元 :sdfpath:`/Bob/Geom/Body` 可能绑定只定义 Renderman 特定的 :usda:`ri:bxdf` 输出的材质 :sdfpath:`/Skin`。尽管祖先绑定（对于网格）比后代绑定弱，但当 GL 渲染器询问 :sdfpath:`/Bob/Geom/Body` 应该使用什么着色网络时，答案应该是祖先图元上定义的 :usda:`glslfx:surface`。这种细微差别指出，解决材质绑定问题必须考虑到识别有用着色网络的更大问题；我们将在本提案的第二部分解决这个问题。

.. code-block:: usda
   :caption: 解析层次结构绑定的材质

   def Material "PreviewMaterial"
   {
   	outputs:glslfx:surface.connect = </PreviewMaterial/PreviewSurface.outputs:surface>
   
   	def Shader "PreviewSurface"
   	{ ... }
   }
   
   def Material "Skin"
   {
   	outputs:ri:surface.connect = </Skin/pxrSurface1.outputs:bxdf>
   
   	def Shader "pxrSurface1"
   	{ ... }
   }
   
   def Xform "Bob"
   {
       rel material:binding = </PreviewMaterial>
   
   	def Xform "Geom"
   	{
   		def Mesh "Body"
   		{
   			rel material:binding = </Skin>
   		}
   	}
   }

在我们使用此绑定机制的几年中，我们遇到了两个关键限制：

    #. **无法为聚合实例内的 gprim 建立直接绑定而不破坏实例。** 

       这在 Maya 等原生允许唯一着色器绑定到实例的系统中可能有问题，如最近报告的 `Issue 332 <https://github.com/PixarAnimationStudios/OpenUSD/issues/332>`_ 。这对我们基于 Katana 的集着色工作流程也有问题，其中一组未着色的实例化组件被引用到集中，我们希望将集级材质绑定到组件内的图元。

    #. **对于"预览"与"完整"渲染等高级区分，我们经常希望在不同粒度级别绑定材质，管理和查询在层次结构不同点绑定的多个材质可能很繁琐。**

       在 Katana 中尤其如此，其中检查材质以发现是否是您想要的材质的成本很高。

其他系统（如 Katana、Houdini Material Style Sheets、MaterialX 和 Maya）允许将材质分配给*集合*，该集合标识应绑定到给定材质的 gprim（或 gprim 的祖先）。在 USD 中，集合由 :usdcpp:`UsdCollectionAPI` 模式中的 *包含* 和 *排除* 关系表示，并且在实例"外部"创作的关系完全可以 targeting 实例 **内部** 的图元，在这种情况下，USD 核心将轻松地将目标解析为"`实例代理图元 <api/_usd__page__scenegraph_instancing.html#Usd_ScenegraphInstancing_InstanceProxies>`_"。这意味着我们可以在实例上方/外部创建引用 *单个实例* 组成部分的集合，并将这些集合绑定到定义在实例内部或外部的材质。

在本文档中，我们提出了一种通过集合绑定材质的模型，着眼于高效评估并仅为您需要的心理/管线复杂性付费，同时提出了一个称为材质用途的新概念，其目标是使用户和渲染器更容易管理和发现与特定渲染任务相关的材质。

基于集合的分配的基本提案
==============================================

目前，:usda:`material:binding` 关系仅限于 targeting 单个材质。我们建议添加另一组可以出现在任何图元上的绑定属性 :usda:`material:binding:collection:XXX`，用于标识要绑定的（材质，集合）对：

    #. :usda:`material:binding:collection` 定义了一个命名空间绑定关系，按命名空间顺序应用，最早排序的绑定关系最强。通常，我们期望绑定集合不相交，因此顺序不重要，但当需要排序时，它依赖于托管图元的 :usdcpp:`本机属性排序 <UsdPrim::GetProperties>`。

    #. 要使 :usda:`material:binding:collection:NAME` 关系成为有效绑定，它必须 targeting 单个材质和单个集合，并表示将目标材质绑定到集合标识的所有位于绑定关系的图元下方的图元。选择作为绑定属性名称最后一个元素的名称无关紧要，除了：

        #. 它为图元上的绑定建立了唯一身份。尝试在同一图元上建立两个相同名称的集合绑定将导致第一个绑定被覆盖。将来，如果我们可以为 Maya 等应用程序建立合理的往返模式，我们可能允许单个集合绑定 targeting 多个集合。

        #. NAME 必须是单个 token，**不是**命名空间的 token 序列。此限制有助于实现本文档后面描述的高级功能（用途）。

    #. 如果图元同时具有创作的 :usda:`material:binding` 和创作的 :usda:`material:binding:collection:XXX` 属性，则"直接" :usda:`material:binding` 比基于集合的分配弱，反映了我们的信念，即这种组合主要出现在定义"后备"材质的情况下，供未被更具体分配 targeting 的任何子图元使用。

    #. 图元包含在集合中的"特异性"与集合的绑定强度**无关**。例如，如果图元包含**有序**集合绑定 :usda:`material:binding:collection:metalBits` 和 :usda:`material:binding:collection:plasticBits`，每个都 targeting 同名的集合，那么如果 *metalBits* 包含 :sdfpath:`/Chair/Back`，而 *plasticBits* 包含 :sdfpath:`/Chair/Back/Brace/Rivet`，则 :sdfpath:`/Chair/Back/Brace/Rivet` 的绑定将是 **metalBits**，因为 *metalBits* 集合比 *plasticBits* 绑定更强，并且包含 :sdfpath:`/Chair/Back/Brace/Rivet` 的祖先。

此 formulation 解决了上一节中提出的两个问题：

    #. 因为我们仍然需要在图元或其祖先之一上使用 :usda:`material:binding:collection:NAME` 关系，所以与绑定关联的任何集合是否标识场景图中任意角落的对象都无关紧要，因为我们知道我们只需要关心位于或低于绑定图元的对象。

    #. 上面第 (3) 项中提出的规则为单个图元提供了解析行为。对于在不同图元上绑定的集合，已经用于直接绑定的简单规则适用：命名空间中较低（更接近叶 gprim）的绑定比祖先上的绑定更强。

基于集合的分配示例
###################################

假设我们有一个由未着色的实例化资产构建的集。该集在其命名空间的某处包含一个名为 :usda:`Desk_Assembly` 的组模型，:usda:`Desk_Assembly` 包含许多组和组件模型，其中包括许多引用的、实例化的"Pencil"模型。着色艺术家在着色器库中定位或创建 :usda:`PinkPearl` 和 :usda:`YellowPaint` 的材质并将它们添加到集中 - 材质本身可以存在于场景中的任何位置。然后，着色艺术家创建集合来标识所有铅笔中的所有橡皮擦和所有铅笔的木质笔杆，将它们创作在 :usda:`Desk_Assembly` 或其他集级图元上（不必是 Pencil 实例的直接祖先）；虽然如果有许多铅笔，声明性集合可能会很大，但我们从中烘焙集合的过程表示（如在 Katana 中创作）通常非常紧凑。对于每个集合，艺术家绑定适当的材质。最后，艺术家将添加两个材质分配（再次在实例化铅笔的祖先上），用于标识这两个集合。结果可能如下所示：

.. code-block:: usda
   :caption: 集着色的 Office_set

   #usda 1.0
   
   over "Office_set"
   {
       def Scope "Materials"
       {
           def Material "Default" { ... }
           def Material "PinkPearl" { ... }
           def Material "YellowPaint" { ... }
   		...
       }
   
       ...
   
       over "Desk_Assembly"
       {
   		rel material:binding = </Office_set/Materials/Default>
   		rel material:binding:collection:Erasers = [</Office_set/Materials/PinkPearl>,
                                                      </Office_set/Desk_Assembly/Cup_grp.collection:Erasers>]
   		rel material:binding:collection:Shafts =  [</Office_set/Materials/YellowPaint>,
                                                      </Office_set/Desk_Assembly/Cup_grp.collection:Shafts> ]
   		 
           over "Cup_grp" 
           {
               rel collection:Erasers:expansionRule = "expandPrims"
               rel collection:Erasers:includes = 
                   [</Office_set/Desk_Assembly/Cup_grp/Pencil_1/Geom/EraserHead>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_2/Geom/EraserHead>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_3/Geom/EraserHead>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_4/Geom/EraserHead>]
               rel collection:Shafts:expansionRule = "expandPrims"
               rel collection:Shafts:includes = 
                   [</Office_set/Desk_Assembly/Cup_grp/Pencil_1/Geom/Shaft>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_2/Geom/Shaft>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_3/Geom/Shaft>,
                    </Office_set/Desk_Assembly/Cup_grp/Pencil_4/Geom/Shaft>]
   
               # Pencil_N 实例是 "Cup_grp" 的子级，但出于我们的目的，甚至不需要在着色层中直接寻址/覆盖它们，因为我们可以在祖先图元上表达所有所需的数据！
   
               ...
           }
       ...
       }
   ...
   }

.. note::

    * "Default" 材质的 :usda:`material:binding` 充当"后备材质"的角色，它将为 Desk_Assembly 中没有任何其他材质绑定的任何图元提供材质定义。它还将出现在要解析的绑定材质列表中，适用于装配中的**所有图元**，但强度较弱

改进 1：指定绑定强度
#########################################

上面的 :usda:`Office_set` 是一个简单的集着色示例，因为没有任何组件模型作为组件资产进行着色。对于 UsdShade 的*简单*资产和用途，我们到目前为止所呈现的内容应该足够了。但让我们考虑电影管线中更现实的示例，其中一些引用到集中的资产未着色，但一些**已经在资产级别着色**，因此当资产被引用到集中时，它们会带来它们的材质和材质分配。因为在组件上建立的绑定将比在包含集级别引入的分组模型上建立的绑定更强，所以现在可能很难或不可能使用既定和 favored 工具"在集级别"分配材质。对于引用的、未实例化的模型，将*可能*通过对绑定图元的许多直接覆盖来覆盖组件级别的绑定。但对于**实例化组件**，如果绑定是在组件模型内部建立的，我们甚至可能没有该选项，而无需取消实例化组件，这是我们希望避免的。

提前思考我们如何表示分层材质并促进诸如"在此集级别，我想在某些子树中的所有（或部分）图元材质上添加一层污垢"之类的创作操作，我们可能希望能够指定绑定的修饰符，可以确定：

    * 绑定是否应该比命名空间中较低位置的绑定更弱（默认）或**更强**

    * 或者，绑定的材质是否应该被命名空间中绑定图元下方的分层材质作为命名的材质层使用......这是推测性的，因为我们尚不清楚我们将如何指定分层材质，但它表明绑定修饰符可能更好地表示为字符串/token 而不是布尔值。

拥有这样的能力还可以帮助解决组件资产的一个关键问题，这些组件资产在其根目录下引用其他完整资产，即，它导致材质出现在不寻常/意外的位置，这在 Katana 中是一个特别的问题，Katana 期望材质位于特定位置。通过在引用（封闭）模型上添加 targeting 并覆盖其引用的子模型上的绑定的绑定，我们可以提供一个模型结构，其中可以发现组件模型的所有使用材质，而无需探索整个模型。

我们可以向绑定模式添加一个 ":usda:`token bindMaterialAs`" 元数据，允许图元上的绑定单独指定其目标强度/层。我们规定元数据出现在每个绑定关系上而不是绑定图元上，因为它将相关数据保持在一起，便于诊断，并且因为将绑定属性从一个图元复制到另一个图元将在无需记住复制源图元的一些元数据的情况下工作。让我们重新审视 Desk_set 示例，并假定一些引用的资产可能已经拥有我们希望在集级别覆盖的材质绑定。这将需要两次应用元数据：每个基于集合的绑定一次，但**不**包括"直接"绑定，因为它只是作为后备：

.. code-block:: usda
   :caption: 集着色的 Office_set

   #usda 1.0
   
   over "Office_set"
   {
       def Scope "Materials"
       {
           def Material "Default" { ... }
           def Material "PinkPearl" { ... }
           def Material "YellowPaint" { ... }
   
   		...
       }
   
       ...
   
       over "Desk_Assembly"
       {
   		# 我们不想使默认材质绑定更强
   		rel material:binding = </Office_set/Materials/Default>
   		rel material:binding:collection:Erasers = [</Office_set/Materials/PinkPearl>,
                                                      </Office_set/Desk_Assembly/Cup_grp.collection:Erasers>] (
   			bindMaterialAs = "strongerThanDescendants" 
   		)
   		rel material:binding:collection:Shafts =  [</Office_set/Materials/YellowPaint>,
                                                      </Office_set/Desk_Assembly/Cup_grp.collection:Shafts> ] (
   			bindMaterialAs = "strongerThanDescendants" 
   		)
   
          # 集合或引用不需要其他更改...
       }
   ...
   }

:usda:`bindMaterialAs` 元数据可以在将来扩展，以接受诸如 "layer:dirt" 之类的 token 以促进层注入，但最初只拥有两个值 ":usda:`weakerThanDescendants`" 和 ":usda:`strongerThanDescendants`"。

改进 2：材质用途
##############################

这里提出的基本材质绑定方案，如果没有上一节中提出的 :usda:`bindMaterialAs` 改进，应该足以满足 USD 的许多用途，但即使是 TurboSquid 的 `StemCell <https://www.turbosquid.com/stemcell-3d-models>`_ 技术也打包了一组纹理，用于向 specular/gloss 信号馈送"用于 DCC 和离线渲染器"，以及另一组纹理，用于向 Metallic PBR 馈送"用于实时游戏引擎"。:bi:`完整` **渲染材质** 和 :bi:`预览` **渲染材质** 之间的这种区分在 VFX 行业中很常见。根据 Pixar 自己的经验，我们发现同时在一个场景中拥有完整和预览材质——以及*几何体与这些材质的绑定*——是可取的，应用程序能够在无需重新组合场景的情况下在它们之间切换。

在 Pixar 的管线中，"完整"着色是为 Renderman 消费而创作的，"预览"着色是为 Hydra 的 OpenGL "stream"后端消费而创作的——但不需要将完整或预览与特定渲染器关联；例如，我们应该能够生成使用预览材质的 Renderman 渲染。我们区分的概念不是哪个特定渲染器重要，而是给定渲染的目标或**用途**是什么，并根据该标准选择"用于着色特定 gprim 的一种材质"。因此，我们提议在我们的绑定模式和材质解析算法中引入**材质用途**的*可选*概念，可能的值包括：

    * **full**
      
      当渲染的用途完全是关于可视化场景的最真实表示，考虑所有光照和材质信息，以最高保真度。

    * **preview**
      
      当渲染服务于其他目标（如场景操作、建模或实时播放）时。延迟和速度通常是预览渲染更关心的问题，因此预览材质通常设计为比完整材质"更轻量"。然而，如果领域受益，完整和预览之间可能存在更基本的表示差异。例如，预览材质可用于强调或沿某些维度对对象进行分类，这些维度对于最终渲染不重要，但对于选择和操作有用，例如以一种方式渲染所有水果，以另一种方式渲染所有蔬菜，以免选择不想要的可食用物。

我们没有理由限制管线或 DCC 中材质用途的可能用途，但为了促进可靠的交换，我们提议使**完整**和**预览**用途成为规范。

确定了概念后，我们需要决定如何编码材质用途。虽然可以使用材质输出终端中的命名方案在*材质内部*编码用途，但我们发现在*材质绑定本身*中编码用途更有用。将用途记录为材质绑定属性而不是材质的内部属性有两个关键优势：

    * 图元可以为不同用途绑定多个材质，每个材质具有不同的公共接口。这是 Pixar 角色管线中经常出现的问题，也是我们当前"单一绑定"模式的问题点。

    * 使用用途作为主要选择器的材质解析只需检查绑定，而不必检查材质本身，即可找到 gprim 的"一种材质"。对于一些 DCC，这提供了显著的性能优势。

要了解用途如何编码和使用，让我们考虑本文档中演示层次结构材质解析的第一个示例的扩展：

.. code-block:: usda
   :caption: 解析层次结构绑定的材质

   def Material "PreviewMaterial"
   {
   	outputs:glslfx:surface.connect = </PreviewMaterial/PreviewSurface.outputs:surface>
   
   	def Shader "PreviewSurface"
   	{ ... }
   }
   
   def Material "Skin"
   {
   	outputs:ri:surface.connect = </Skin/pxrSurface1.outputs:bxdf>
   
   	def Shader "pxrSurface1"
   	{ ... }
   }
   
   def Material "Leather"
   {
   	outputs:surface.connect = </Leather/uberSurface.outputs:out>
   
   	def Shader "uberSurface"
   	{ ... }
   }
   
   
   def Xform "Bob"
   {
       rel material:binding:preview = </PreviewMaterial>
   
   	def Xform "Geom"
   	{
   		def Mesh "Body"
   		{
   			rel material:binding:full = </Skin>
   		}
   
           def Mesh "Belt"
           {
               rel material:binding = </Leather>
           }
   	}
   }

在这个示例中，我们看到三个绑定到三种不同材质。值得注意的是：

    * **用途通过关系名称编码**

      而不是作为绑定关系上的元数据。这使得用途在大多数 DCC 中更加突出，也使在单个图元上编码多个绑定更容易维护和理解（因为，作为元数据，如果我们想为不同用途将不同材质绑定到同一集合，我们需要任意调整绑定属性名称以确保唯一性）。

    * **我们保留了添加没有特定用途的绑定的能力** 
      
      :sdfpath:`/Bob/Geom/Belt` 上的绑定是当前的简单 :usda:`material:binding` 关系。与无用途绑定相关的**语义**是充当"后备"或"全用途"绑定，当请求特定用途但没有更具体的绑定时。这解决了几个问题：

        * **向后兼容性**

          现有材质绑定在新方案中继续工作，永久有效

        * **简单需求产生简单的场景描述**

          着色不需要特殊处理的资产可以简单地绑定材质而不带任何特定用途，这意味着它们将可用于所有用途请求。

        * **有助于部署"库材质" -** 
          
          如果我们花时间制作可重用的材质，其中包含预览可用和最终渲染可用的着色器，要求我们绑定的每个 gprim 实际创建*两个* targeting 同一图元的绑定关系将是不幸的。我们可以改用全用途绑定。

    * **类似地，对于基于集合的绑定...** *预览*材质的绑定属性看起来像

.. code-block:: usda

   rel material:binding:collection:preview:Erasers = </Materials/PinkPearl>

因此，仅从有效绑定关系名称中的 token 数量，我们立即知道其角色：

    * **两个 token** ：后备、"全用途"、直接绑定，:usda:`material:binding`

    * **三个 token** ：用途受限的、直接的、后备绑定，例如 :usda:`material:binding:preview`

    * **四个 token** ：全用途、基于集合的绑定，例如 :usda:`material:binding:collection:metalBits`

    * **五个 token** ：用途受限的、基于集合的绑定，例如 :usda:`material:binding:collection:full:metalBits`

因此，使用示例，如果我们询问任一 gprim 的 :bi:`预览` 用途材质，我们将得到 :sdfpath:`/PreviewMaterial`，因为 :sdfpath:`/Bob` 上的 :usda:`material:binding:preview` 绑定为所有后代图元提供预览用途材质，并且命名空间中没有其他预览特定的绑定。如果我们询问 :bi:`完整` 绑定，我们将为 :sdfpath:`/Bob/Geom/Body` 得到 :sdfpath:`/Skin`，感谢其 :usda:`material:binding:full` 绑定，**并且**为 :sdfpath:`/Bob/Geom/Belt` 得到 :sdfpath:`/Leather`，因为其 :usda:`material:binding` 关系将替代缺乏特定的 :bi:`完整` 用途绑定。最后，如果我们移除或阻止 :sdfpath:`/Bob` 上的 :usda:`material:binding:preview` 绑定，然后解析*预览*绑定，我们将为 :sdfpath:`/Bob/Geom/Body` 得到**无绑定**，但为 :sdfpath:`/Bob/Geom/Belt` 得到 :sdfpath:`/Leather`，同样因为全用途绑定为预览填充，就像为完整填充一样。

材质解析：确定任何几何图元的绑定材质
######################################################################

我们将*材质解析*定义为渲染器为每个可渲染基元选择**单个** :cpp:`UsdShadeMaterial` 的过程，从中提取构建将在照明和位移计算中使用的着色/位移着色器/运算符所需的数据。在现有的仅直接绑定系统或提议的双重直接/集合绑定系统中，通常会有一个有序的*可能*材质列表可供选择——即绑定到给定图元或其祖先图元的材质。

在此新 OM 之前的材质解析算法要求客户端潜在地搜索列表中的所有材质，从最强的开始，仅在找到他们正在寻找的特定输出终端时停止——或者如果没有材质候选者。除了需要检查所有材质的负担外，这意味着可能没有"一个绑定材质"，因为理论上，我们可以自由地在层次结构中不同点绑定的不同材质上创作表面和位移终端/网络。

随着**材质用途**的引入，我们寻求通过将材质用途参数化来简化解析步骤，并要求每个材质包含用途所需的所有着色，以便解析过程中*可以*有单个结果材质。在客户端 API 级别，我们只接受单个用途（*预览*或*完整*），自动添加全用途绑定作为第二个较弱的绑定源。如果需要，我们可以选择提供返回我们解析的实际用途（指定的或全用途后备）的 API，以及找到获胜绑定的图元等。

以下是 :cpp:`GetBoundMaterial()` 的非常未优化的伪代码，用于给定图元 :bi:`prim` ：

.. code-block:: cpp
   :caption: GetBoundMaterial()

   UsdShadeMaterial GetBoundMaterial(UsdPrim const& prim, TfToken const  &materialPurpose)
   {
       vector<TfToken> materialPurposes = { materialPurpose, UsdShadeMaterial::AllPurpose };
       for (auto const& purpose : materialPurposes){ 
           UsdShadeMaterial> boundMaterial;
           for (p = prim; not p.IsPseudoRoot(); p = p.GetParent())
           {
   	        if ( DirectBindingStrongerThanDescendants(p, purpose) or not boundMaterial)
   	        {
   		        if (UsdShadeMaterial directBind = GetDirectlyBoundMaterialForPurpose(p, purpose))
                       boundMaterial = directBind;
   	        }
       
               for (auto const& collBinding : GetCollectionMaterialBindingsForPurpose(p, purpose))
               {
   	            if (collBinding.GetCollection().Contains(prim) and
                       (collBinding.IsStrongerThanDescendants() or not boundMaterial)){
                       boundMaterial = collBinding.GetMaterial();
                       // 我们匹配的第一个将始终是我们关心的唯一一个
                       break;
                   }
   	        }
           }
   
           if (boundMaterial)
               return boundMaterial;
       }
   
       return UsdShadeMaterial();
   }

UsdShade API
############

目前，材质绑定作为 :cpp:`UsdShadeMaterial` 上的一些静态方法公开。鉴于我们正在向绑定添加的大量新增功能和 API，我们提议遵循与 UsdSkel 类似的路径，并添加一个 :cpp:`UsdShadeMaterialBindingAPI`，应用于几何图元，其中包含所有与绑定相关的修改器和查询。

基于集合的绑定的分析
====================================

**优点**

    #. 此编码很好地映射到 Katana 中材质分配的创作方式，特别是在集着色工作流程中。它还 closely matches MaterialX 的材质分配编码。无法为子实例化几何分配材质也是 Autodesk 工程团队调查 USD 编码着色时的早期（等待解决）障碍之一。

    #. 此编码捕获了我们过去发现有用但需要更昂贵地即时计算的分组信息。例如，REYES 架构中的着色器合并等优化从查找绑定到每个着色器的所有 gprim 中受益，以便着色器可以仅发射和绑定一次，然后是受影响的 gprim。虽然该特定优化在 RIS 架构中可能不再相关，但现在我们可以轻松推理绑定到每个着色器的对象集合这一事实可能在其他计算中有益。

    #. 此编码允许从建模到着色的更正式交接，特别是对于复杂模型。建模者可以制作和交付标识这些通常统一着色的图元组（和 facesets）的集合，而不是依赖命名约定来标识建筑物中的所有窗户玻璃或汽车中所有相同构造的螺栓。

**缺点**

    #. 虽然直接绑定编码和基于集合的编码都需要遍历祖先以发现任何单个 gprim 的分配，但回答单个 gprim 问题所需的工作量对于基于集合的编码来说要昂贵得多，因为我们可能需要解析绑定到 gprim 的所有祖先的所有集合以执行成员资格测试。实际上，我们必须为任何想要逐个 gprim 查找分配的客户端提供高效、记忆化的材质分配计算，目前所有已知客户端都是如此。

    #. 如果材质分配集合和绑定是在组件模型根目录上创作的，正如人们可能合理决定做的那样，并且模型是实例化的（如在 Pixar 的管线中常见），那么 :cpp:`UsdStage` 上这些实例的"原型"将没有绑定信息，因为我们不在原型的根图元上组合任何属性，这些属性都可以由实例本身覆盖。集合和绑定将在**实例根**本身上表达，根据实例化的性质，每个实例可以自由变化。鉴于我们不期望需要在每个实例上变化绑定，我们希望能够获得我们从知道数据封装在原型内部而获得的实例化好处，因此只需计算一次并由所有实例共享。因此，我们提议促进**在组件模型内部创作集合和绑定**。在 Pixar 的管线中，这意味着在 :sdfpath:`/MODEL/Geom` 上创作集合和材质绑定。这不一定是模式要求，但如果遵循此模式，计算将更加高效。

集成
===========

Katana 导入
#############

我们在 pxrUsdIn 中翻译基于集合的绑定方面有相当大的灵活性。着眼于往返，我们可能希望尽可能保留 UsdShade 编码；最大的影响（除了新的数据模型/表示供下游管线用户使用）是需要创建一个新的材质解析器 op，将其注入配方中的适当位置。Steve LaVietes 认为它应该能够利用 Katana 现有的基于模式的评估基础设施，并且在性能上不应比直接绑定有实质性劣势。**然而**，虽然我们可能会发现方便地编码大多数基于集合的绑定，使得集合创作在集合 targeting 的图元的祖先上，但在 USD 中没有性能原因要求集合仅 targeting 其拥有图元下方的对象，我们不想对客户组织集合的能力施加此类限制。Katana 实现必须为此类情况做好准备，尽管我们将宣传材质集合作者的"最佳实践"以获得最佳的 Katana 消费性能。

Maya I/O
########

基于集合的材质绑定与 Maya 的本机编码很好地映射。然而，Maya 不支持：

    * 材质的层次结构解析（如本文档开头示例中所述）。因此，这是我们在将 USD 导入 Maya 时已经面临（目前忽略）的问题。

    * 几何层次结构中的任何"绑定点"概念。在 Maya 中，所有集合（集）和材质都是全局范围的（除了唯一的、每个实例的绑定数组，它们在逻辑上与 dag 中的实例关联），材质绑定集仅适用于集的所有目标。如果往返是一个问题，我们需要找出一种方法来保留 Maya 导入上的绑定信息。

我们希望借助其受 MaterialX 启发的模式/集合绑定，与 Maya 有更紧密的匹配。

Houdini
#######

我们尚未深入探讨 Houdini I/O 的影响，但希望很快进行。

剩余问题
===================

性能
###########

毫无疑问，对于任何给定的单个图元，"材质解析"算法在使用基于集合的材质分配时会变得更加昂贵。以前，我们只需要为任何图元的每个祖先解析单个关系。现在，除了解析相同的关系外，我们可能还需要根据 :usda:`material:bind:collections` 关系 targeting 的任何数量的集合评估图元的路径。解析材质的唯一合理方法是通过自上而下（作为主遍历的一部分或之前）的场景遍历来发现、计算和缓存结果，或者通过记忆化。前一种方法更适合线程，也是我们可能为 UsdImaging 追求的选项，然而我们提供的"计算机"也将提交仅记忆化回答单个图元查询所需的子计算的请求，允许后续查询在适用时重用结果。

有人对此类缓存计算机的内存消耗提出了潜在担忧；我们需要监控批处理和交互式渲染应用程序中的内存消耗。

对渲染器实例化的影响
##################################

此材质绑定更改的主要动机是支持在不破坏实例化的情况下对实例化资产进行（重新）着色。这不会损害我们从实例化中获得的两个主要优势——:cpp:`UsdStage` 上减少的图元计数以及在渲染器中共享 diced 几何——但它确实意味着直接支持聚合实例化的渲染器（Renderman 和 HdStream 肯定支持，Arnold 不支持，不确定其他渲染器）需要在两个聚合实例绑定不同材质集时优雅地回退到 gprim 级别实例化。这是 Hd 本身解决的问题吗？还是它希望将（聚合实例，解析的材质闭包）对传递给后端以根据需要应用/转换？

值得注意的是，Houdini 已经允许类似但更强大和程序化的机制，允许材质和材质参数覆盖可以渗透到"packed prims"（Houdini 的聚合实例等效物）中。此机制称为 `Material Stylesheets <http://www.sidefx.com/docs/houdini/shade/stylesheets>`_；它与 Pixar 对 Katana 的"Material Override"运算符（MOP）的改进精神相似，当 MOP 以将其应用绑定到几何层次结构的特定部分的模式使用时——然而 MOP 不能在 Katana 本机实例内部变化实例特定的几何。另一方面，Houdini 的 Material Stylesheets 只能（我们相信）由 Mantra 渲染器消费。

材质分层
#################

虽然在我们**拥有**材质分层方案之前几乎没有可能回答这个问题，但问题仍然是基于集合的分配将与材质分层有什么交互。
