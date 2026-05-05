.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst   

==================
端到端示例
==================

.. image:: http://openusd.org/images/tut_end_to_end.jpg

本教程旨在在一个极其简化的管线中展示 USD。本教程的文件位于 :filename:`USD/extras/usd/tutorials/endToEnd`。

文件概述：

    * assets：此文件夹包含教程中使用的一些文件。它还包含一些几何体，以防您不想自己创作它们。

    * scripts：我们在教程中使用的一些通用脚本。我们已尝试对它们进行文档化。欢迎随意探索，或使用 :option:`-h` 运行它们。

    * tutorial_scripts：专门针对本教程的脚本。它们可能具有硬编码的路径，旨在从教程根目录运行。我们也对这些进行了文档化，但它们主要用于本教程。

目标：

    * 如何从 :program:`Maya` 生成 USD 文件

    * 如何内省 USD 文件

    * 如何使用代码操作 USD 文件

创建资产
#############

引导启动
*********

我们将首先运行一个为我们引导启动资产的脚本。以下命令将在 "models/Ball" 目录内创建一个名为 "Ball" 的空资产。

.. code-block:: console

   python scripts/create_asset.py Ball --shadingVariantLayer -o models/Ball

继续查看它创建的文件：

.. code-block:: console

   ls models/Ball
   usdcat models/Ball/*.usd
   usdview models/Ball/Ball.usd

没有几何体，但如果 :ref:`toolset:usdview` 打开时没有错误，我们就有了一个很好的开始。我们将在下一部分添加几何体。

.. note:: 将模型放在它们自己的目录中便于管理版本等，但您在站点上布局文件的方式可能会有所不同。这种特定结构是一个示例，并不是让 USD 工作所必需的。

我们还需要一个 Table 用于此示例，所以请继续运行：

.. code-block:: console

   python scripts/create_asset.py Table -o models/Table

Maya
****

.. note:: 以前与 USD 一起分发的 :program:`Maya` 插件已合并到 Autodesk `maya-usd <https://github.com/Autodesk/maya-usd>`_ 仓库中。本教程的这一部分保留在此以供历史参考。
   
   您可以通过使用仓库中提供的几何体并跳至 :ref:`tut_end_to_end:Shading Variants` 部分来继续本教程。
   
   .. code-block:: console
   
      cp assets/Ball/Ball.maya.usd models/Ball/Ball.maya.usd
      cp assets/Table/Table.maya.usd models/Table/Table.maya.usd
      usdview models/Ball/Ball.usd
      usdview models/Table/Table.usd
      
   您应该看到 Ball 资产的类似球体的网格。

加载 Maya 插件
====================

在 :program:`Maya` 内部，加载 :mono:`pxrUsdMaya` 插件。这可以通过插件管理器（:menuselection:`Windows --> Settings/Preferences --> Plug-in Manager`）完成，或在 MEL 脚本窗口中输入以下命令

.. code-block:: none
   :caption: MEL

   loadPlugin pxrUsd

导出 ball 资产
========================

在 :program:`Maya` 中打开 Ball.ma 文件。此文件包含简单球体的几何体和着色：

.. code-block:: console

   maya assets/Ball/Ball.ma

要导出此场景，选择球体，选择 :menuselection:`File --> Export Selection`，并在 :guilabel:`Files of type` 下选择 :mono:`pxrUsdExport`。

确保在 :guilabel:`shading mode` 下选择 RfM。在文件浏览器中，找到 :filename:`models/Ball/Ball.maya.usd` 并覆盖保存。

**保存设置：**

.. image:: http://openusd.org/images/tut_end_to_end_save_settings.png

您现在可以尝试查看：

.. code-block:: console

   usdview models/Ball/Ball.usd
   # 在 usdview 中，您可以通过 ctrl+- 和 ctrl+= 查看不同级别的细分

导出 table 资产
=========================

在 :program:`Maya` 中打开 Table.ma 文件。

.. code-block:: console

   maya assets/Table/Table.ma

选择场景中的 table，然后选择 :menuselection:`File --> Export Selection`。在 **Files of type** 下选择 :mono:`pxrUsdExport`。

与 Ball 一样，确保在 **shading mode** 下选择 RfM。在文件浏览器中，找到 :filename:`models/Table/Table.maya.usd` 并覆盖保存。

**此时，您应该已经为 Ball 和 Table 创作了几何体和着色信息。如果您无法完成此部分，请参阅上面的说明以复制预导出资产的说明。**

着色变体
****************

我们将完全通过代码向 Ball 添加着色变体。请参阅 :filename:`tutorial_scripts/add_shadingVariants.py`。

首先将 Ball 纹理复制到您的 Ball 目录中：

.. code-block:: console

   cp -r assets/Ball/tex models/Ball/

使用 Python 脚本向 Ball 添加着色变体：

.. code-block:: console

   python tutorial_scripts/add_shadingVariants.py
   
   usdcat models/Ball/Ball.shadingVariants.usda

此脚本假定您一直在跟随教程，并期望存在带有来自 :program:`Maya` 文件着色的 Ball 模型。如果您调整了某些内容，可能需要进入并修改该脚本。

我们为本教程保持网络非常简单。如果您在 :program:`usdview` 中查看 Ball 模型，然后选择 :filename`/Ball`，选择 Meta Data 选项卡并使用 **shadingVariant** 下拉菜单更改为具有不同颜色的变体。

.. code-block:: console

   usdview models/Ball/Ball.usd

.. image:: http://openusd.org/images/tut_end_to_end_model_ball.png

布景装饰
************

我们将创建一个 set 模型，将 Table 和一组标准的 15 个 Ball 模型组合在一起。

.. code-block:: console

   python tutorial_scripts/create_Room_set.py
   usdview models/Room_set/Room_set.usd

此脚本假定您一直在跟随教程，并期望存在 Ball 和 Table 模型。它还对这些问题的大小做出了一些假设。如果您调整了某些内容，可能需要进入并修改该脚本。

另外，请注意我们正在对其他资产硬编码绝对路径。路径解析器插件提供了更好的机制，允许您通过其他方式定位资产。

您可能需要移动相机才能看到如下图所示的 table 和 balls。

.. image:: http://openusd.org/images/tut_end_to_end_model_room_set.png

镜头工作
#########

在这里，我们将模拟序列和镜头可能如何结构的示例。这将说明 USD 组合的一些好处。由于您的结构可能有所不同，我们将首先定义一些术语并解释我们将要创建的结构。

序列是相关镜头的集合。镜头将（通过子层化）包括与其序列关联的所有场景描述。这种结构允许您将影响多个镜头的意见放在一个位置。我们还将使每个序列从全局/共享的 :filename:`shot.usd` 文件继承意见。这使得我们可以在一个地方定义整体结构。那是放置您到处都需要的东西（例如相机）的好地方。

我们组织工作的另一个轴是按部门。例如，镜头可以有布局层、动画层和模拟层。序列也是如此。我们将构建一个具有以下层（从最强到最弱）的镜头

.. code-block:: console

   # 镜头层
   s00_01.usd
   s00_01_sim.usd
   s00_01_anim.usd
   s00_01_layout.usd
   s00_01_sets.usd
   
   # 序列层
   s00.usd
   s00_sim.usd
   s00_anim.usd
   s00_layout.usd
   s00_sets.usd
   
   # 全局
   shot.usd

.. note:: USD 没有"镜头"或"序列"的概念。同样，这只是一个示例，这种结构对于 USD 来说不是必需的。

序列/镜头设置
*******************

:filename:`scripts/create_shot.py` 脚本将帮助设置序列和镜头。首先，看看 :filename:`assets/shot.usd` 中定义的结构：

.. code-block:: console

   usdcat assets/shot.usd

让我们设置序列。即使我们正在制作序列，我们也将使用 :filename:`create_shot.py` 脚本：

.. code-block:: console

   python scripts/create_shot.py s00 -o shots/s00 -b assets/shot.usd

这在目录 :filename:`shots/s00` 中创建了一个引用 :filename:`assets/shot.usd` 的序列（注意 :filename:`create_shot.py` 的 :option:`-b` 参数按原样创作该引用）。

现在是镜头：

.. code-block:: console

   python scripts/create_shot.py s00_01 -o shots/s00_01 -b shots/s00/s00.usd

现在，您应该具有前面部分中定义的层结构。镜头的意见将覆盖序列或"全局"层中较弱的意见。

.. note:: 在实际生产中，您可能会结构化您的文件以使 :filename:`s00_01` 和 :filename:`s00` 之间的依赖关系更加明显。

由于这是新创建的镜头和序列，其中除了 assets/shot.usd 中的内容外不应该有任何内容，而该内容应该只是相机。

.. code-block:: python

   usdview shots/s00_01/s00_01.usd

简单镜头工作
================

现在我们将开始运行一些脚本。首先，在序列级别，我们将引入 :filename:`Room_set` 资产。

.. code-block:: console

   python tutorial_scripts/add_set_to_s00.py
   usdview shots/s00/s00.usd

现在，假设布局 TD 添加了一个 cue ball，移除了一些不需要的道具，并定位了相机

.. code-block:: console

   # 注意 s00_01 引入了来自 s00 的意见
   usdview shots/s00_01/s00_01.usd
   
   # 欢迎在以下每个步骤之间内省生成的文件。
   python tutorial_scripts/layout_shot_s00_01.py
   python tutorial_scripts/anim_shot_s00_01.py

.. image:: http://openusd.org/images/tut_end_to_end_s00_01.png

渲染
######

.. note:: Katana USD 插件在版本 20.05 中从 USD 发行版中删除，转而使用 Foundry 支持的插件 `托管在 GitHub 上 <https://github.com/TheFoundryVisionmongers/KatanaUsdPlugins>`_。本教程的这一部分未经过常规测试，但保留在此以供历史参考。

我们现在将在 :program:`Katana` 中渲染我们的镜头。在 endToEnd 教程目录的根目录中，运行：

.. code-block:: console

   katana assets/simple.katana

USD 文件通过提供的 :code:`PxrusdIn` 节点读入。可选相机合并到场景中（以解决从 USD 文件中的相机渲染时的已知问题）。在 gaffer 节点中创建了一个简单的灯光。

要渲染场景，右键单击 :code:`RenderSettings` 节点并选择"Preview Render"。

.. image:: http://openusd.org/images/tut_end_to_end_render_settings.png

就是这样！

欢迎通过修改脚本或添加您自己的几何体和着色来试验本教程。

