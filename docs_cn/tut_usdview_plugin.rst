.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst   

=========================
创建 Usdview 插件
=========================

在本教程中，我们将为 :program:`usdview` 创建一个新的 Python 插件，并学习如何使用 :program:`usdview` API。

设置 PluginContainer
============================

首先，我们将创建一个新目录来存放我们的新插件。我们可以将此目录放在 USD 构建将查找插件的任何位置，但将其嵌套在可以容纳其他插件的目录中是个好主意，以防我们将来想要安装更多插件。

.. code-block:: console

  mkdir -p <some path>/usdviewPlugins/tutorialPlugin/

我们现在想在插件模块的 __init__.py 文件中创建一个新的 PluginContainer 类。

.. code-block:: python
   :caption: tutorialPlugin/__init__.py

   from pxr import Tf
   from pxr.Usdviewq.plugin import PluginContainer
   
   
   def printMessage(usdviewApi):
       print("Hello, World!")
   
   
   class TutorialPluginContainer(PluginContainer):
   
       def registerPlugins(self, plugRegistry, usdviewApi):
   
           self._printMessage = plugRegistry.registerCommandPlugin(
               "TutorialPluginContainer.printMessage",
               "Print Message",
               printMessage)
   
       def configureView(self, plugRegistry, plugUIBuilder):
   
           tutMenu = plugUIBuilder.findOrCreateMenu("Tutorial")
           tutMenu.addItem(self._printMessage)
   
   Tf.Type.Define(TutorialPluginContainer)

PluginContainer 只是知道如何注册新命令插件并将它们添加到 usdview UI 的对象。这是通过两种方法完成的：

当加载 :python:`PluginContainer` 时，usdview 的插件系统首先调用 :python:`registerPlugins()`，这使容器有机会将其命令插件添加到插件注册表中。每个命令插件需要一个标识符字符串、显示名称和回调函数。标识符必须是全局唯一的，因此好的做法是在插件容器名称前添加前缀。所有命令插件回调都将 :python:`usdviewApi` 对象作为其唯一参数（我们将在后面学习如何使用 API）。在我们的示例中，我们注册了一个新插件，在调用时打印"Hello, World!"。

在 :python:`PluginContainer` 注册了所有命令插件后，它有机会在 :python:`configureView()` 方法中将它们暴露给 usdview 的 UI。目前，插件只能在 usdview 的菜单栏中创建简单菜单以及打开新的 Qt 窗口。我们的示例创建了一个名为"Tutorial"的新菜单，并将我们的"printMessage"命令插件添加到菜单中。

由于插件是通过 Pixar 的 `libplug <api/plug_page_front.html>`_ 库加载的，我们还需要将我们的 :python:`PluginContainer` 定义为新的 Tf.Type。这只是让 libplug 稍后找到容器。我们还需要在插件目录中创建一个新的 plugInfo.json 文件，我们现在就这样做。

.. code-block:: json
   :caption: tutorialPlugin/plugInfo.json

   {
       "Plugins": [
           {
               "Type": "python",
               "Name": "tutorialPlugin",
               "Info": {
                   "Types": {
                       "tutorialPlugin.TutorialPluginContainer": {
                           "bases": ["pxr.Usdviewq.plugin.PluginContainer"],
                           "displayName": "Usdview Tutorial Plugin"
                       }
                   }
               }
           }
       ]
   }

在制作插件容器时，我们需要从上述示例中更改的所有内容就是"Name"字段，以匹配我们插件的 Python 模块名称，将"tutorialPlugin.TutorialPluginContainer"类型更改为匹配我们的 :python:`PluginContainer` 类型名称，并更新"displayName"。

最后，我们需要配置环境。libplug 通过直接导入模块来加载 Python 插件，因此我们需要确保我们的插件目录列在我们的 `PYTHONPATH` 环境变量中。对于此示例，上面创建的 :filename:`usdviewPlugins/` 的路径将添加到 `PYTHONPATH`。如果尝试 sendMail.py 示例，:filename:`extras/usd/examples/usdviewPlugins` 将是相关的插件目录。

如果我们希望 libplug 加载我们的插件，我们还需要将插件目录的路径添加到 `PXR_PLUGINPATH_NAME` 环境变量中。在此示例中，这将是 :filename:`tutorialPlugin/` 的路径。

此时，如果我们打开 :program:`usdview`，我们应该会看到一个新的"Tutorial"菜单。如果我们打开此菜单并选择"Print Message"，我们应该会在控制台中看到"Hello, World!"。如果"Tutorial"菜单未出现，请尝试在上述环境变量中使用完整路径，并确保文件命名为准确的 `__init__.py` 和 `plugInfo.json`。

恭喜！我们刚刚创建了一个新的 :program:`usdview` 插件！

使用 usdview API
=====================

现在我们可以创建命令插件，我们可以开始使用 :python:`usdviewApi` 对象与 :program:`usdview` 交互。下面概述了 API 功能。有关所有 API 功能的完整列表，请在 :program:`usdview` 中打开解释器窗口（:menuselection:`Window --> Interpreter`），并输入 :python:`help(usdviewApi)`。

    * :python:`usdviewApi.dataModel` - usdview 状态的完整表示。插件可用的大多数数据和功能都可通过数据模型获得。

        * :python:`stage` - 当前的 Usd.Stage 对象。

        * :python:`currentFrame` - usdview 的当前帧。

        * :python:`viewSettings` - 仅影响视口的设置集合。这些设置中的大多数通常使用 usdview 的"Display"菜单控制。下面列出了一些示例。

            * :python:`complexity` - 场景的细分复杂度。

            * :python:`freeCamera` - 当 :program:`usdview` 不通过相机图元查看时使用的相机对象。插件可以修改此相机以更改视图。

            * :python:`renderMode` - 用于渲染模型的模式（平滑着色、平面着色、线框等）。

        * :python:`selection` - 图元和属性选择的当前状态。

            * 常用图元选择方法：:python:`getFocusPrim()`、:python:`getPrims()`、:python:`setPrim(prim)`、:python:`addPrim(prim)`、:python:`clearPrims()`

            * 常用属性选择方法：:python:`getFocusProp()`、:python:`getProps()`、:python:`setProp(prop)`、:python:`addProp(prop)`、:python:`clearProps()`

    * :python:`usdviewApi.qMainWindow` - usdview 的 Qt MainWindow 对象。它可以用作其他 Qt 窗口和对话框的父级，但不应用于任何其他目的。

    * :python:`usdviewApi.PrintStatus(msg)` - 在 :program:`usdview` 窗口底部打印状态消息。

    * :python:`GrabViewportShot()`/:python:`GrabWindowShot()` - 捕获视口或整个主窗口的屏幕截图，并将其作为 QImage 返回。

延迟导入
=================

:program:`usdview` 旨在快速启动，因此要成为一个好的 :program:`usdview` 公民，我们应该确保我们的插件尽可能快地加载。有时，导入其他 Python 模块需要 noticeable 的时间量，因此在第一次调用我们的命令插件时懒惰地导入它们是个好主意。

最简单的方法是将我们的插件逻辑放入单独的 Python 文件中，并使用 PluginContainers 上可用的 :python:`deferredImport(moduleName)` 方法。让我们修复上面的示例以使用此方法。

首先，我们将 printMessage 函数放入名为 printer.py 的新 Python 文件中。此函数不需要任何重型导入，因此我们只需在导入文件时打印一条消息，以便我们知道它已正确延迟。

.. code-block:: python
   :caption: tutorialPlugin/printer.py

   print("Imported printer!")
   
   
   def printMessage(usdviewApi):
       print("Hello, World!")

然后，我们将以正常方式（尚未延迟）在 __init__.py 中导入模块，并确保从此新模块调用 printMessage 函数。

.. code-block:: python
   :caption: tutorialPlugin/__init__.py - 正常导入

   from pxr import Tf
   from pxr.Usdviewq.plugin import PluginContainer
   
   from . import printer
   
   
   class TutorialPluginContainer(PluginContainer):
   
       def registerPlugins(self, plugRegistry, usdviewApi):
   
           self._printMessage = plugRegistry.registerCommandPlugin(
               "TutorialPluginContainer.printMessage",
               "Print Message",
               printer.printMessage)
   
       def configureView(self, plugRegistry, plugUIBuilder):
   
           tutMenu = plugUIBuilder.findOrCreateMenu("Tutorial")
           tutMenu.addItem(self._printMessage)
   
   Tf.Type.Define(TutorialPluginContainer)

如果我们现在运行 :program:`usdview`，我们会立即在控制台中看到消息"Imported printer!"。现在，我们将进行延迟导入。

.. code-block:: python
   :caption: tutorialPlugin/__init__.py - 延迟导入

   from pxr import Tf
   from pxr.Usdviewq.plugin import PluginContainer
   
   
   class TutorialPluginContainer(PluginContainer):
   
       def registerPlugins(self, plugRegistry, usdviewApi):
   
           printer = self.deferredImport(".printer")
           self._printMessage = plugRegistry.registerCommandPlugin(
               "TutorialPluginContainer.printMessage",
               "Print Message",
               printer.printMessage)
   
       def configureView(self, plugRegistry, plugUIBuilder):
   
           tutMenu = plugUIBuilder.findOrCreateMenu("Tutorial")
           tutMenu.addItem(self._printMessage)
   
   Tf.Type.Define(TutorialPluginContainer)

我们所做的只是从导入中删除 printer 并添加第 9 行。deferredImport 方法只返回一个假模块对象，并假装知道我们访问它的任何函数。第一次调用其函数之一时，它实际上导入目标模块并调用其函数。

.. note:: :python:`deferredImport` 在导入之前对目标模块一无所知，因此它假设我们引用的任何对象都是模块中的函数。如果它引用目标模块上不存在的函数，我们将收到 ImportError。

如果我们再次运行 :program:`usdview`，在我们调用 :python:`printMessage` 之前不会看到"Imported printer!"消息。模块只导入一次，因此多次调用 :python:`printMessage` 只会在第一次打印消息。

SendMail 示例插件
=======================

USD 发行版在 :filename:`USD/extras/usd/examples/usdviewPlugins/sendMail.py` 提供了一个示例插件文件。我们可以将此插件添加到我们的 :python:`PluginContainer` 中，并指定 :python:`sendMail.SendMail` 作为命令回调函数。

调用 SendMail 时，会打开一个对话框，提示用户发送包含 :program:`usdview` 屏幕截图的电子邮件。用户可以修改电子邮件的收件人、主题和正文，并选择是发送整个主 :program:`usdview` 窗口的屏幕截图还是仅发送渲染视口的屏幕截图。

如果我们检查 :filename:`sendMail.py`，我们可以看到它调用 :python:`usdviewApi.GrabWindowShot()` 和 :python:`usdviewApi.GrabViewportShot()` 来捕获两种类型的屏幕截图。我们还可以看到一个使用 :python:`usdviewApi.qMainWindow` 创建父级到 :program:`usdview` 主窗口的对话框的示例。插件还包括来自 API 的几个数据片段到电子邮件正文中。

在生产环境中组织 usdview 插件
======================================================

虽然 :python:`PluginContainer` 系统允许发现和执行任意数量的插件模块，但其设计旨在使"非构建专家"更容易添加新的 :program:`usdview` 插件。虽然在这个简单的教程中，我们的 :python:`registerPlugins()` 方法只注册了一个命令，但它能够注册任意数量的命令，并且 :python:`configureView()` 可以创建和配置任意数量的菜单。**将所有插件放在单个模块中**，这是我们在 Pixar 所做的，有两个优点：

    #. 一旦维护者设置了该模块，希望添加新插件的用户就不需要了解或修改任何 plugInfo.json 文件

    #. 当设置发生在单个位置时，将所有命令组织成连贯、有序的菜单集要容易得多。
