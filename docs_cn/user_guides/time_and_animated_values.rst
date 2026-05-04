.. include:: ../rolesAndUtils.rst

.. _time_and_animated_values:

########################
时间和动画值
########################

OpenUSD 支持创作不解析为单个静态值而是随时间变化的动画值。此功能通常用于描述 USD 场景中的动画，但也可用于需要时变值的任何场景，如模拟。

为了支持动画值，OpenUSD 提供创作动画值、随时间查询和插值值以及使用动画数据"剪辑"的功能。

.. contents:: 目录
    :local:
    :depth: 3

.. _time_understanding_timecodes:

***********************
理解时间码
***********************

时间码是 USD 的基本时间坐标。时间码本身是无单位的，不一定在概念上映射到"每秒帧数"。时间码也不代表其他行业标准时间码，如 SMPTE。保持时间码无单位使客户端能够以最适合其应用程序的方式编码时变数据，同时 OpenUSD 仍提供将时间码映射到实时单位以进行解码和播放的机制，如下面 :ref:`time_scaling_timecodes_to_real_time` 中所述。

时间码在 USD 层中编码为数值（双精度）。以下简单示例显示动画属性值（使用 :ref:`时间样本 <usdglossary-timesample>`）表示为时间码和值对（在本例中，指定沿 X 轴平移的浮点值）。

.. code-block:: usda

   double xformOp:translateX.timeSamples = {
        1: 0,
        25: 10,
        99: 5,
    }

时间码最常用于作为动画值的时间坐标，如上所示。但是，您也可以指定属性或元数据字段的值类型为时间码。

.. code-block:: usda

    def "PrimA"
    (
        # 具有时间码值类型的自定义元数据
        customData = {
            timecode timeCodeMetadata = 24
        }
    )
    {
        # 具有时间码值类型的属性
        timecode timeCodeAttr = 24
    }

以这种方式使用时，属性或元数据字段的值将受到通过组合的任何时间码缩放或偏移的影响，如 :ref:`time_working_with_timecode_offsets` 中所述。

.. admonition:: 避免使用无限时间码

    在处理时间码时，您可能会遇到想要使用"无限"时间坐标的情况。例如，您可能有一个动画属性，想要在时间"负无穷大"设置任意"最早"值，以便稍后调整时间码。

    虽然 OpenUSD 允许使用和查询无限（-inf/inf）时间码，但我们强烈不建议使用无限时间码。使用无限时间码创建的 TimeCodeRanges 不被视为有效，DCC 工具可能无法表示无限时间码，并且使用无限时间码可能会造成未来的不兼容性。

.. _time_working_with_timecodes_programmatically:

以编程方式使用时间码
=======================================

OpenUSD 提供以编程方式使用时间码的方法，适用于您想要在特定时间码或时间码范围内查询动画属性的情况。以下示例 Python 代码演示使用时间码 API 查询和创作用动画值。请注意，虽然在查询动画属性时可以使用双精度值，但我们建议使用时间码以确保未来兼容性。

.. code-block:: python

    # 给定具有动画值的属性，获取特定时间码的值
    # （可能是插值的）
    workTimeCode = Usd.TimeCode(14)
    workValue = translate_attr.Get(workTimeCode)

    # 在特定时间码设置新值（对于此示例，我们假设
    # 属性使用时间样本进行动画值）
    newTimeCode = Usd.TimeCode(24)
    translate_attr.Set(2, newTimeCode)

在以编程方式使用时间码时，有些情况下时间码的确切数值未知或无法表示。OpenUSD 为这些情况提供以下功能。

* 对于您要查找一组时间码中"最早"时间的情况，OpenUSD 提供 :usdcpp:`UsdTimeCode.EarliestTime() <UsdTimeCode::EarliestTime()>`。例如，如果您有以下 :usda:`xformOp:translateX` 属性的动画值：

  .. code-block:: usda

     double xformOp:translateX.timeSamples = {
         3: 5,
         25: 10,
         99: 5,
     }

  以下 Python 查询将在 :usda:`xformOp:translateX` 的最早时间码获取属性值（对于此示例，最早时间码 3 处的值为 5）。

  .. code-block:: python

     earliestValue = translate_attr.Get(Usd.TimeCode.EarliestTime())

* 对于您想要给定时间码之前的值的情况，OpenUSD 提供 :usdcpp:`UsdTimeCode.PreTime(time) <UsdTimeCode::PreTime(double)>`。这在属性的值可以在特定时间码不连续变化的情况下很有用，例如，评估具有"保持"插值值的属性，或在给定时间码具有双值结点的样条时。:usdcpp:`UsdTimeCode.PreTime(time) <UsdTimeCode::PreTime(double)>` 将评估属性动画值在时间从"左侧"接近给定时间时的极限。例如，使用与我们之前使用的相同的 :usda:`xformOp:translateX` 属性动画值集：

  .. code-block:: usda

     double xformOp:translateX.timeSamples = {
         3: 5,
         25: 10,
         99: 5,
     }

  以下 Python 查询将在时间码 25 之前获取 :usda:`xformOp:translateX` 属性的属性值（在此示例中将评估为 10.0，因为插值值在时间码 25 处是连续的）。

  .. code-block:: python

     preValue = translate_attr.Get(Usd.TimeCode.PreTime(25))

* OpenUSD 有一个特殊的"Default"哨兵时间码坐标。:usdcpp:`Default <UsdTimeCode::Default()>` 时间码用于处理具有 :ref:`默认值 <usdglossary-defaultvalue>` 的属性——"静态"、非时变值，与属性的动画值（如果有）分开。在不平等比较中，Default 时间码被认为小于任何数值时间码，包括 :mono:`EarliestTime()`。以下 Python 示例查询 :usda:`xformOp:translateX` 属性的默认值（如果有）。

  .. code-block:: python

     defaultValue = translate_attr.Get(Usd.TimeCode.Default())

.. _time_scaling_timecodes_to_real_time:

将时间码映射到实时
==============================

动画值的时间码坐标通过按层的 :usda:`timeCodesPerSecond` 元数据缩放来映射到实时秒。以下示例将 :usda:`timeCodesPerSecond` 设置为 24。

.. code-block:: usda

    #usda 1.0
    (
        timeCodesPerSecond = 24
    )

假设场景使用从 0 开始的时间码范围，这意味着时间码 240 将对应于 10 秒的实时。

OpenUSD 还提供遗留的 :usda:`framesPerSecond` 层元数据，用作在播放设备（DCC 工具、:program:`usdview` 等）中查看动画时期望的播放速率的指示。
