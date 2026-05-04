.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst             

===========================================
Hello World - 创建您的第一个 USD 舞台
===========================================

本教程逐步介绍如何创建一个包含变换和球体的简单 USD 舞台。

USD 的 Python
##############

#. 打开 :filename:`USD/extras/usd/tutorials/helloWorld/helloWorld.py` 查看创建和导出舞台的 Python 脚本。它应该如下所示。

   .. code-block:: python

      from pxr import Usd, UsdGeom
      stage = Usd.Stage.CreateNew('HelloWorld.usda')
      xformPrim = UsdGeom.Xform.Define(stage, '/hello')
      spherePrim = UsdGeom.Sphere.Define(stage, '/hello/world')
      stage.GetRootLayer().Save()

#. 执行 Python 脚本以创建 :filename:`HelloWorld.usda`。

   .. code-block:: sh

      $ python extras/usd/tutorials/helloWorld/helloWorld.py

       

可视化舞台
#####################

使用 :ref:`toolset:usdview` 可视化和检查舞台。

#. 在 usdview 中打开舞台：

   .. code-block:: sh

      $ usdview HelloWorld.usda

   .. image:: http://openusd.org/images/tut_helloworld_sphere_1.png

#. 您可以使用 :menuselection:`Display --> Complexity` 菜单项细化几何体，或使用热键 :kbd:`Ctrl-+` 和 :kbd:`Ctrl--` 增加或减少细化程度。

   .. image:: http://openusd.org/images/tut_helloworld_sphere_2.png

#. 您还可以通过按 :kbd:`i` 或使用 :menuselection:`Window --> Interpreter` 菜单项调出嵌入式 Python 解释器。此解释器有一个内置的 API 对象 :python:`usdviewApi` ，其中包含一些有用的变量。一个是 :python:`usdviewApi.prim` ，它在当前选定的图元集中层次结构上引用第一个图元。

   通过在视口中单击球体或在左侧的树视图中单击其名称 :usda:`world` 来选择球体。然后尝试以下命令：

   >>> usdviewApi.prim
   Usd.Prim(</hello/world>)
   >>> usdviewApi.prim.GetTypeName()
   'Sphere'
   >>> usdviewApi.prim.GetAttribute('radius').Get()
   1.0

查看和编辑 USD 文件内容
#####################################

导出的文件可以通过 :ref:`toolset:usdcat` 进行人类可读，并通过 :ref:`toolset:usdedit` 进行文本编辑（两者在默认安装中都位于 :filename:`USD_INSTALL_ROOT/bin` 中）。:ref:`toolset:usdedit` 程序将在您的 :envvar:`EDITOR` 中以纯文本形式打开任何 .usd 文件，无论其底层格式如何，并在编辑完成后以其原始格式保存回去。有关更多详细信息，请参阅 :ref:`toolset:usdedit` 。

这个特定示例可以直接在文本编辑器中编辑，因为我们创建了具有 :filename:`.usda` 扩展名的基于文本的 USD 文件。如果我们改为创建了具有 :filename:`.usdc` 扩展名的二进制 usd 文件，:ref:`toolset:usdcat` 和 :ref:`toolset:usdedit` 都可以同样工作。

.. code-block:: usda

   #usda 1.0
   
   def Xform "hello"
   {
       def Sphere "world"
       {
       }
   }

.. admonition:: 进一步阅读
   
   * :usdcpp:`UsdStage` 是场景描述的最外层容器，它拥有并将组合的图元呈现为场景图。

   * :usdcpp:`UsdPrim` 是 :usdcpp:`UsdStage` 上唯一的持久场景图对象。

