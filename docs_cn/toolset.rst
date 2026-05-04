###########
USD 工具集
###########

.. include:: rolesAndUtils.rst

*******
usdedit
*******

:program:`usdedit` 是一个简单的脚本，它将任何单个 USD 可读文件转换为其（临时）:filename:`.usda` 文本等效文件，并在您选择的编辑器中打开结果，编辑器从 :envvar:`EDITOR` 环境变量中获取。退出编辑器后，对临时文件的任何更改都将转换回原始文件的格式（假设该格式的 :code:`FileFormatPlugin` 允许写入），并且原始文件的内容将被编辑后的内容替换。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdedit start ====
   :end-before: ==== usdedit end ====

**注意：**

    * :code:`usdedit foo.abc` 可以作为 Alembic 编辑器（使用 USD 模式）处理 Alembic 文件中我们转换器当前处理的所有元素。然而，由于我们尚未涵盖 Alembic 模式的所有方面，请小心并**不要**对用作源文件的 Alembic 文件使用 *usdedit*，因为往返转换是有损的！

    * 在包含大量密集数值数据的非常大的文件上运行 :program:`usdedit` 可能需要很长时间，在您的临时区域（Python 的 :python:`tempfile` 包决定放置的位置）创建非常大的文本文件，并可能超出编辑器的可扩展性限制。

******
usdcat
******

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdcat start ====
   :end-before: ==== usdcat end ====

**注意：**

    * :program:`usdcat` 的多文件输入不会对单独文件中的内容进行任何类型的合并（目前也没有这样的实用程序来这样做；将该问题参数化是一个有趣的挑战！）；它只是按顺序转储每个文件的内容。

    * :option:`--flatten` 选项使用 `UsdStage::Export() <http://openusd.org/docs/api/class_usd_stage.html#a0185cf581fbcceba34d567c6bc73d351>`_ ，正如人们所期望的那样，它在结果中"烘焙"所有组合运算符的效果，同时删除运算符本身；这既适用于命名空间运算符（如引用、子层和变体），也适用于值解析运算符（如层和引用时间偏移）。展平舞台*确实保留* `USD 原生实例化 <http://openusd.org/docs/api/_usd__page__scenegraph_instancing.html>`_ ，方法是将每个原型展平到生成的层中，并在每个实例上添加对其相应原型的引用。因此，导出的数据在结构上可能与参与源文件中的不同，但应与源文件的评估/计算相同。

*******
usddiff
*******

:program:`usddiff` 对两个命名的 USD 可读文件运行 :program:`usdcat` 的结果进行差异比较。它目前相当基础，有以下限制，但即使如此也可能非常有用。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usddiff start ====
   :end-before: ==== usddiff end ====

**注意：**

    * :program:`usddiff` 不进行任何模糊数值比较。最轻微的精度差异都会导致差异。

*******
usdview
*******

:program:`usdview` 是功能最全面的 USD 工具，结合了交互式 GL 预览、场景图导航和内省、一组（不断增长的）诊断和调试设施，以及交互式 Python 解释器。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdview start ====
   :end-before: ==== usdview end ====

**命令行选项的进一步说明**

    * :option:`--renderer` ：可用于选择已安装插件的任何渲染委托。默认的 Hydra 渲染器是 Storm。

    * :option:`--select primPath` ：加载并成像整个舞台，但在图元浏览器中选择 *primPath*，并将自由相机定位，就像按下了 :kbd:`f`（"框选"）热键一样。

    * :option:`--mask primPath [primPath ...]` ：以掩码模式打开舞台，仅限于这些路径，仅查看舞台上图元的子集。

    * :option:`--norender` ：如果不需要舞台的渲染可视化，只需要访问数据的导航和检查，此选项可以大幅减少启动时间和文件 I/O。如果您碰巧选择某些菜单/快捷键选项，终端中可能会出现一些错误，因为我们尚未对此模式进行清理。然而，错误应该是无害的。

    * :option:`--unloaded` ：填充舞台时不包含任何负载。对于由对带有负载构建的模型的引用构成的场景，这可以在 compose 和呈现场景中所有图元所需时间的一小部分内创建摘要 :ref:`模型层次结构 <glossary:Model Hierarchy>` 视图。然后，您可以使用"编辑 > 加载"菜单或浏览器中的右键上下文菜单*加载*或*卸载*图元层次结构的子树。

    * :option:`--numThreads` ：这将确定 Hydra 渲染器、边界框计算机和其他多线程计算能够使用的线程数。

    * :option:`--complexity` ：Hydra 使用 OpenSubdiv 来细化 :usda:`subdivisionScheme` 不是多边形的网格 gprims。:code:`low` 的复杂度表示无细分，以获得最高性能和最低保真度。

*********
usdrecord
*********

:program:`usdrecord` 是一个命令行实用程序，用于生成 USD 舞台的图像（或图像序列）。此工具输出的图像由 Hydra 生成，等同于 `usdview`_ 中查看器中显示的图像。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdrecord start ====
   :end-before: ==== usdrecord end ====

**命令行选项的进一步说明**

    * :option:`--camera` ：当给出相机名称或图元路径时，将从该相机视角生成场景图像。否则，将使用默认相机框选舞台上的所有几何体（类似于 `usdview`_ 中的自由相机）。

**********
usdresolve
**********

命令行 ArResolver 资产路径解析。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdresolve start ====
   :end-before: ==== usdresolve end ====

*******
usdtree
*******

在终端中打印类似 unix tree 的 USD 层或组合摘要。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdtree start ====
   :end-before: ==== usdtree end ====

******
usdzip
******

用于从 USD 组合及其引用的资产（图像和其他未来资产）创建 :doc:`USDZ 包 <spec_usdz>` 的实用程序。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdzip start ====
   :end-before: ==== usdzip end ====

**********
usdchecker
**********

:program:`usdchecker` 尝试使用一系列将随时间演变的规则和指标来验证 USD 或 usdz 文件。此工具目前提供了最佳保证，确保资产能够被 Hydra 正确交换和渲染。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdchecker start ====
   :end-before: ==== usdchecker end ====

************************
usdfixbrokenpixarschemas
************************

:program:`usdfixbrokenpixarschemas` 尝试修复 usd(a|c|z) 层，以应对较新的皮克斯模式修订引入的任何更新。请注意，这并不提供修复 `usdchecker`_ 中列出的所有验证测试的机制。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdfixbrokenpixarschemas start ====
   :end-before: ==== usdfixbrokenpixarschemas end ====

*********
usdstitch
*********

:program:`usdstitch` 将任意数量的 usd 文件聚合到单个文件中。此过程不同于 :ref:`展平舞台 <glossary:Flatten>` 。主要区别是：

    * :program:`usdstitch` 的结果将包含输入文件序列中图元上存在的 :ref:`组合弧 <glossary:Composition Arcs>` 的有序并集，而 :program:`usdcat --flatten` 通过评估或 :ref:`展平 <glossary:Flatten>` 组合意见来删除组合弧。

    * :program:`usdstitch` 合并输入文件序列中的 :ref:`时间采样 <glossary:TimeSample>` ，而展平仅保留包含时间采样的最强层的时间采样，这与 :ref:`值解析 <glossary:Value Resolution>` 如何解释舞台上的分层时间采样一致。

:program:`usdstitch` 的目标和目的是创建其所有输入文件的时间-wise *合并*，就好像每个文件代表完整场景的时间片，而我们希望将所有场景合并在一起。这既不等同于舞台展平（如前所述），也不会产生与展平 :ref:`层栈 <glossary:LayerStack>` 等效的结果，后者是将根层的所有（嵌套）:ref:`子层 <glossary:SubLayers>` 组合到单个层中的过程，保留*所有*组合弧（子层除外）并保证相同的评估行为，从而（纯粹地）将 N 层优化为一层。可以使用 `usdcat`_ 及其 :option:`--flattenLayerStack` 选项来展平 LayerStack。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdstitch start ====
   :end-before: ==== usdstitch end ====

**************
usdstitchclips
**************

:program:`usdstitchclips` 是一个工具，它使用 :ref:`值剪辑 <glossary:Value Clips>` 功能生成跨一组 USD 文件共享的公共图元（及其所有后代图元）的聚合表示。此实用程序将提供输入文件的值剪辑表示，这些文件假定形成顺序动画，由序列中每个层的 `startTimeCode <http://openusd.org/docs/api/class_usd_stage.html#a3657dfbec23dce4bc59e890eadbdbe6b>`_ 和 :usda:`endTimeCode` 确定。它生成两个文件，如下面的用法输出所述：

    * :filename:`result.topology.usd` - 此文件将包含所有输入文件的联合图元和特性拓扑及元数据——即，出现在*任何*输入 USD 文件中的所有图元和特性。

    * :filename:`result.usd` - 此文件将最少包含由 :option:`--clipPath` 命令参数描述的图元层次结构，以在 *CLIPPATH* 处托管值剪辑元数据。这意味着在生成的组合中，命名空间中 *CLIPPATH* 处或下方的所有图元将从输入剪辑层接收值。:filename:`result.usd` 还将在其根图元（*CLIPPATH* 的根路径组件）上包含对 :filename:`result.topology.usd` 中同名图元的引用。

:filename:`result.usd` 适合 :ref:`子层化 <glossary:SubLayers>` 到 :ref:`层栈 <glossary:LayerStack>` 中，其动画（在 *CLIPPATH* 处）旨在由输入文件提供。

请注意，缝合结果的动画内容**完全依赖**于输入 USD 文件中时间采样的布局。因此，特别是：

    * 如果输入文件仅包含 :ref:`默认值 <glossary:Default Value>` ，则不会有动画，因为值剪辑只查找时间采样值。

    * 当**未**指定 :option:`--templateMetadata` 参数时，每个剪辑层的 *startTimeCode* 和 *endTimeCode* 元数据将用于确定该剪辑将激活的时间范围，并且将消耗剪辑层内该范围内的所有时间采样。

    * 当**已**指定 :option:`--templateMetadata` 参数时，每个剪辑将激活的范围由必需的 :option:`--templatePath` 参数和两个可选参数 :option:`--stride` 和 :option:`--activeOffset` 确定：

      * :option:`--templatePath`：表示资产路径名称形式的类正则表达式模板字符串。这可以是两种形式之一：:filename:`'path/basename.###.usd'` 和 :filename:`'path/basename.###.###.usd'` 。这些分别表示整数阶段时间和非整数阶段时间。在这两种情况下，每个部分中的哈希数量是可变的，并表示 USD 在查找资产路径时要应用多少填充。请注意，USD 对此字符串的格式很严格：必须正好有一组或两组哈希，如果有两组，它们必须相邻，用点分隔。

      * :option:`--stride`：可选的（双精度浮点数）数字，表示 USD 在查找要解析的文件时将递增的步长。例如，给定起始时间 12、结束时间 25、模板字符串 :filename:`'path/basename.#.usd'` 和步长 6，USD 将尝试解析以下路径：:filename:`'path/basename.12.usd'` 、:filename:`'path/basename.18.usd'` 和 :filename:`'path/basename.24.usd'` 。**如果未指定步长，USD 将使用值 1.0。**

      * :option:`--activeOffset`：可选的（双精度浮点数）数字，表示 USD 在计算 :usda:`clipActive` 值时将使用的偏移量，该值确定每个剪辑激活的时间范围。

        给定起始时间 101、结束时间 103、步长 1 和偏移量 0.5，USD 将生成以下内容：

        - clipTimes = [(100.5,100.5), (101,101), (102,102), (103,103), (103.5,103.5)]
        - clipActive = [(101.5, 0), (102.5, 1), (103.5, 2)]

        换句话说，偏移量允许我们滑动 USD 将在其中查找要映射到舞台时间的时间采样的每个剪辑窗口，而不是简单地使用每个剪辑文件名暗示的窗口。**注意** *ACTIVEOFFSET* 不能超过 *STRIDE* 的绝对值。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdstitchclips start ====
   :end-before: ==== usdstitchclips end ====

************
usddumpcrate
************

:program:`usddumpcrate` 提供有关使用 :ref:`USD 的 Crate 文件格式 <glossary:Crate File Format>` 编码的 usd 文件的信息。这对于非常低级别的调试很有用。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usddumpcrate start ====
   :end-before: ==== usddumpcrate end ====

*******
sdfdump
*******

提供有关 :ref:`Sdf 层 <glossary:Layer>` 的信息，它们是 USD 数据的容器。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== sdfdump start ====
   :end-before: ==== sdfdump end ====

*********
sdffilter
*********

以各种格式（包括类似 usda 的格式）提供有关 :ref:`Sdf 层 <glossary:Layer>` 或层的指定（过滤）部分的信息。用途范围从查找特定特性的完整信息，到创建"适合 Web/索引显示"的 USD 文件版本，省略大型数组数据。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== sdffilter start ====
   :end-before: ==== sdffilter end ====

*********************
usdmeasureperformance
*********************

用于测量 :program:`usdview` 资产性能的辅助脚本。推荐用法是 ``usdmeasureperformance <asset.usd> -i 10 --agg min -o <metrics.yaml>``。如果在给定资产文件的同一目录中存在以 :filename:`overrides.usda` 结尾的文件，则该文件将作为 ``--sessionLayer`` 提供给 :program:`usdview` 和 :program:`testusdview` 调用。这允许提供特定的变体选择等。将使用 os.listdir 找到的第一个文件。确保资产目录中只有一个以 :filename:`overrides.usda` 结尾的文件以消除歧义。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdmeasureperformance start ====
   :end-before: ==== usdmeasureperformance end ====

.. _toolset_usdgenschema:

************
usdGenSchema
************

USD 提供了一个代码生成器脚本 :program:`usdGenSchema` ，用于创建新模式类。该脚本由 USD 层（通常命名为 :filename:`schema.usda` ）驱动，并为其中定义的所有模式类生成必要的 C++ 类和支持的 Python 代码。

运行 ``usdGenSchema`` 为 :filename:`schema.usda` 中定义的模式类在当前目录中生成代码。如果 :program:`usdGenSchema` 检测到与生成的代码有任何差异，它将更新当前目录中任何预先存在的文件。在运行 :program:`usdGenSchema` 之前，请确保这些文件是可编辑的。

如果您使用 :ref:`toolset_usdinitschema` 创建了模式模块，则在添加新模式类并运行 :program:`usdGenSchema` 时，模式 :filename:`CMakeLists.txt` 和 :filename:`module.cpp` 文件将保持最新，除了任何添加的测试，这些测试必须手动添加到 CMakeLists.txt 中。如果您是手动创建 :filename:`CMakeLists.txt` 或 :filename:`module.cpp` 和/或最初*没有*使用 :program:`usdInitSchema` ，则 :program:`usdGenSchema` 不会更新这些文件，您需要在添加新模式类时手动更新这些文件。

有关开发模式的更多详细信息，请参阅 `使用 usdGenSchema 创建新模式类 <api/_usd__page__generating_schemas.html>`__。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdGenSchema start ====
   :end-before: ==== usdGenSchema end ====

*******************
usdgenschemafromsdr
*******************

使用 :program:`usdgenschemafromsdr` 为 JSON 配置文件（默认为 :filename:`schemaConfig.json` ）中提供的 sdrNodes（着色器等）生成 :filename:`schema.usda` 、:filename:`generatedSchema.usda` 和 :filename:`plugInfo.json` 文件。

:program:`usdgenschemafromsdr` 默认生成无代码模式，但可以在 JSON 配置文件中启用生成模式 API 代码的选项。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdgenschemafromsdr start ====
   :end-before: ==== usdgenschemafromsdr end ====

.. _toolset_usdinitschema:

*************
usdInitSchema
*************

使用 :program:`usdInitSchema` 首次设置模式模块。它为以下内容生成模板：

- :filename:`CMakeLists.txt`
- :filename:`_init_.py`
- :filename:`module.cpp`
- :filename:`schema.usda`
- :filename:`schemaUserDoc.usda`

创建新 :filename:`pxr/usd/testModule` 模式模块的示例用法：

- 运行 ``usdInitSchema testModule pxr/usd/testModule pxr/usd``
- 用模式类填充创建的 :filename:`schema.usda` 。使用模式类用户文档更新 :filename:`userDoc/schemaUserDoc.usda` （有关模式用户文档的更多信息，请参阅 docs/README.md）。
- 在新模块目录中运行 :ref:`usdGenSchema <toolset_usdgenschema>` ，根据需要为新模式类生成代码。
- 在 :filename:`CMakeLists.txt` 中，在"LIBRARIES"下列出依赖库。如果有任何非模式代码类，请在"CPPFILES"下添加它们。模式类和生成的文件将自动构建。
- 如果有非模式类，请以 ``TF_WRAP(CPP_class_name);`` 格式在 :filename:`module.cpp` 中列出它们。
- 如果使用 OpenUSD 构建系统，请将 ``testModule`` 添加到父目录中的 DIRS 列表。

注意：如果不使用 OpenUSD 构建系统，可能需要 :filename:`moduleDeps.cpp` 。如果是这样，请使用 ``--genModuleDeps`` 标志运行 :program:`usdInitSchema` 。然后需要手动更新 :filename:`moduleDeps.cpp` 文件以包含模块依赖项。

.. literalinclude:: toolset.help
   :language: none
   :start-after: ==== usdInitSchema start ====
   :end-before: ==== usdInitSchema end ====
