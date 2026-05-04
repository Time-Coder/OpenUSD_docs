.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst

=============================================
变换、动画和层偏移
=============================================

本教程构建了一个旋转陀螺玩具的示例场景，说明了以下主题：

我们通过从一个包含静态几何体的 USD 文件开始，将其引用到另一个 USD 文件中，叠加动画，然后使用第三个 USD 文件来引用并重新计时该动画，从而创建场景。

为了充分说明这些概念，我们逐步介绍一个 Python 脚本，该脚本使用 Python USD API 执行这些步骤，并显示生成的文本 :filename:`.usda` 输出。

脚本和数据文件位于 USD 发行版的 :filename:`USD/extras/usd/tutorials/animatedTop` 目录下。在该目录中运行 :filename:`generate_examples.py` 以生成下面显示的每个步骤的所有代码片段。

静态几何体
***************

玩具几何体是在 Houdini 中建模为旋转曲线，随后进行每面颜色分配作为 Houdini 顶点属性。模型被导出到文件 :filename:`USD/extras/usd/tutorials/animatedTop/top.geom.usd`。

USD 发行版附带了 :ref:`toolset:usdview`，这是一个用于检查 USD 文件的轻量级工具。在该文件上运行 :program:`usdview`，我们可以看到几何体如下所示：

.. image:: http://openusd.org/images/tut_xforms_geom.png

.. admonition:: 选择"向上"轴

   计算机图形管线几乎总是选择一个轴来表示"向上"方向。常见的选择是 +Y 和 +Z。

   作为管线交换格式，USD 提供了配置站点默认值的方法，以及为每个文件存储显式选择的方法。有关详细信息，请参阅 `编码舞台 UpAxis <api/group___usd_geom_up_axis__group.html>`_。

   在此处的示例中，我们使用 +Z 作为向上轴，并在每个文件中写出此选择，以便无论您的站点配置如何，它们都能正常工作。

使用动画变换移动对象：旋转陀螺
**************************************************************

让我们让陀螺旋转起来。在典型的生产管线中，绑定和动画会在专用软件包中设置，然后将结果导出到 USD。在这里，我们将手动创建 USD 文件来说明基本概念。

添加动画需要创作随时间变化的值。USD 使用无单位的 :ref:`时间码 <usdglossary-timecode>` 和 :ref:`时间码到现实世界秒的缩放 <usdglossary-timecodes-scaled>` 来表示时间值。为了建立值动画化的时间范围，根层可以在其层元数据中指定开始和结束时间码以及时间码缩放。对于本教程，我们将使用 USD 的电影默认值每秒 24 帧，并在 :filename:`Step1.usda` 中指定 8 秒的范围：

.. code-block:: python
   :caption: 步骤 1

   # 这是 USD 教程中的示例脚本，
   # "变换、动画和层偏移"。
   #
   # 运行时，它将在当前目录中生成一系列 usda 文件，
   # 说明教程中的每个步骤。
   #
   from pxr import Usd, UsdGeom, Gf, Sdf, Ts
   
   def MakeInitialStage(path):
       stage = Usd.Stage.CreateNew(path)
       UsdGeom.SetStageUpAxis(stage, UsdGeom.Tokens.z)
       stage.SetStartTimeCode(1)
       stage.SetEndTimeCode(192)
       return stage

   def Step1():
       stage = MakeInitialStage('Step1.usda')
       stage.SetMetadata('comment', '步骤 1：开始和结束时间码')
       stage.Save()

.. code-block:: usda
   :caption: Step1.usda

   #usda 1.0
   (
       "步骤 1：开始和结束时间码"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )

您可以在此文件上运行 :program:`usdview`，但视口将大部分为空，因为我们尚未添加任何几何体。

让我们使用 :usdcpp:`UsdReferences` API 添加对静态陀螺模型的引用：

.. code-block:: python
   :caption: 步骤 2

   def AddReferenceToGeometry(stage, path):
       geom = UsdGeom.Xform.Define(stage, path)
       geom.GetPrim().GetReferences().AddReference('./top.geom.usd')
       return geom

   def Step2():
       stage = MakeInitialStage('Step2.usda')
       stage.SetMetadata('comment', '步骤 2：几何体引用')
       top = AddReferenceToGeometry(stage, '/Top')
       stage.Save()

.. code-block:: usda
   :caption: Step2.usda

   #usda 1.0
   (
       "步骤 2：几何体引用"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )
   
   def Xform "Top" (
       prepend references = @./top.geom.usd@
   )
   {
   }

这将向我们的场景中添加一个 :usda:`Top` 图元，其详细信息从几何体文件中引用进来。

.. admonition:: 为什么使用 :usda:`prepend`？

   您可能已经注意到上面的引用语句中的 :usda:`prepend` 操作。:usda:`Prepend` 意味着，当此层与其他层组合以填充舞台时，引用将插入到可能存在于较弱子层中的任何引用之前。这确保了引用的内容将比可能存在于其他较弱层中的任何引用弧贡献更强的意见。

   换句话说，:usda:`prepend` 提供了将一个层应用于另一个层之上时期望的直观结果。这是 :usdcpp:`UsdReferences` API 默认将创建的内容。您可以使用 :cpp:`position` 参数指定其他选项，但这应该很少有必要。

接下来，让我们添加动画覆盖以使陀螺旋转。

空间变换（如旋转或平移）是计算机图形学中的标准概念。USD 使用 :usdcpp:`UsdGeomXformable` 模式表示变换（也称为"xforms"）。它可以将这些类型的操作编码为一组相关属性。在这里，我们将在 Z 轴上添加旋转，并使用时间样本以度为单位变化旋转量：

.. code-block:: python
   :caption: 步骤 3

   def AddSpin(top):
       spin = top.AddRotateZOp(opSuffix='spin')
       spin.Set(time=1, value=0)
       spin.Set(time=192, value=1440)

   def Step3():
       stage = MakeInitialStage('Step3.usda')
       stage.SetMetadata('comment', '步骤 3：添加旋转动画')
       top = AddReferenceToGeometry(stage, '/Top')
       AddSpin(top)
       stage.Save()

.. code-block:: usda
   :caption: Step3.usda

   #usda 1.0
   (
       "步骤 3：添加旋转动画"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )
   
   def Xform "Top" (
       prepend references = @./top.geom.usd@
   )
   {
       float xformOp:rotateZ:spin.timeSamples = {
           1: 0,
           192: 1440,
       }
       uniform token[] xformOpOrder = ["xformOp:rotateZ:spin"]
   }

:usdcpp:`UsdGeomXformable` 使用属性的名称来编码其含义。在这里，:usda:`rotateZ` 部分指定 Z 轴上的旋转，而 :usda:`spin` 是描述性后缀。相关变换操作有类似的名称；有关详细信息，请参阅 :cpp:`UsdGeomXformable` 模式。即使目前只有一个变换，为了使其生效，我们必须将期望的顺序表达为 :usda:`xformOpOrder` 属性。

对于时间样本，USD 应用 `线性插值过滤器 <api/class_usd_attribute.html#Usd_AttributeInterpolation>`_ 从时间样本重建属性值。旋转以度表示，因此在 192 帧动画过程中提供 4 圈旋转。

在 :program:`usdview` 中，您可以使用右下角的 **播放** 按钮或窗口底部的滑块来播放动画。

.. image:: http://openusd.org/images/tut_xforms_step3_usdview.png

从时间样本切换到样条
**************************************

在上一步中，我们使用 :ref:`时间样本 <usdglossary-timesample>` 设置旋转的动画值。时间样本易于创作，并支持线性插值，这使得时间样本成为表示以相当恒定速率变化的动画值的良好选择（例如，以恒定速度移动的物体）。

然而，对于更复杂的动画，时间样本可能变得更难处理。如果我们希望陀螺最初旋转较慢然后加速，我们需要添加更多时间样本来正确表示这一点。

此外，时间样本不能"循环"，这意味着我们无法轻松表示重复的动画而无需复制时间样本。在上一步中，我们通过将旋转值设置为 1440 度使陀螺完整旋转 4 次。如果我们想要一组不同的 4 次旋转，我们必须为 360、720 和 1080 度设置额外的时间样本。

.. note::

    USD 确实提供了一种通过 :ref:`值剪辑 <usdglossary-valueclips>` 有效循环时间样本的方法，但是值剪辑的创作更为复杂。

为了支持更复杂的、可能循环的动画，USD 支持 :ref:`样条 <usdglossary-spline>`。样条允许在具有结点和可调整切线的曲线上进行更复杂的值插值，以及指定循环的样条或样条的部分。

让我们用循环 360 度旋转 4 次的样条替换旋转的时间样本。

.. code-block:: python
   :caption: 步骤 3A

   def AddSpinSpline(top):
       spin = top.AddRotateZOp(opSuffix='spin')
       spinAttr = spin.GetAttr()
       typeName = str(spinAttr.GetTypeName())
       spline = Ts.Spline(typeName)
       spline.SetKnot(Ts.Knot(
            typeName = typeName,
            time = 0,
            value = 0,
            nextInterp = Ts.InterpLinear,
            ))
       lp = Ts.LoopParams()
       lp.protoStart = 0
       lp.protoEnd = 48
       lp.numPostLoops = 3
       lp.valueOffset = 360
       spline.SetInnerLoopParams(lp)
       spinAttr.SetSpline(spline)
   def Step3A():
       stage = MakeInitialStage('Step3A.usda')
       stage.SetMetadata('comment', '步骤 3A：使用样条代替时间样本')
       top = AddReferenceToGeometry(stage, '/Top')
       AddSpinSpline(top)
       stage.Save()

.. code-block:: usda
   :caption: Step3A.usda

    #usda 1.0
    (
        "步骤 3A：使用样条代替时间样本"
        endTimeCode = 192
        startTimeCode = 0
        upAxis = "Z"
    )

    def Xform "Top" (
        prepend references = @./top.geom.usd@
    )
    {
        float xformOp:rotateZ:spin.spline = {
            loop: (0, 48, 0, 3, 360),
            0: 0; pre (0, 0); post linear,
        }
        uniform token[] xformOpOrder = ["xformOp:rotateZ:spin"]
    }

.. note::

    在此示例中，我们使用循环计数 3（循环值偏移为 360）来匹配使用时间样本产生的 4 次完整旋转。然而，USD 还支持样条外推，可用于将曲线扩展或重复到无穷大（在播放工具中受根层中指定的开始和结束时间码限制）。我们将在后面的步骤中重新讨论这一点 (:ref:`tutxforms-extrapolation`)。

在 :program:`usdview` 中打开 :filename:`Step3A.usda`。您可以再次使用 **播放** 按钮预览动画。您还可以通过在场景树视图中选择"Top"，然后在属性浏览器中选择"xformOp:rotateZ:spin"属性来将旋转值查看为样条。元数据/值视图中的 **值** 选项卡应显示样条。您还可以右键单击属性并选择"查看样条"以在单独的窗口中查看样条。

.. image:: http://openusd.org/images/tut_xforms_step3a_usdview.png

使用 :usda:`xformOpOrder` 链接多个变换
***********************************************************

在真实的旋转陀螺中，重力导致陀螺倾斜。让我们添加"倾斜"旋转来表示这一点。请注意，我们在旋转 **之前** 添加倾斜：

.. code-block:: python
   :caption: 步骤 4

   def AddTilt(top):
       tilt = top.AddRotateXOp(opSuffix='tilt')
       tilt.Set(value=12)

   def Step4():
       stage = MakeInitialStage('Step4.usda')
       stage.SetMetadata('comment', '步骤 4：添加倾斜')
       top = AddReferenceToGeometry(stage, '/Top')
       AddTilt(top)
       AddSpinSpline(top)
       stage.Save()

.. code-block:: usda
   :caption: 步骤 4

   #usda 1.0
   (
       "步骤 4：添加倾斜"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )
   
   def Xform "Top" (
       prepend references = @./top.geom.usd@
   )
   {
       float xformOp:rotateX:tilt = 12
       float xformOp:rotateZ:spin.spline = {
           loop: (0, 48, 0, 3, 360),
           0: 0; pre (0, 0); post linear,
       }
       uniform token[] xformOpOrder = ["xformOp:rotateX:tilt", "xformOp:rotateZ:spin"]
   }

这是结果。旋转轴现在倾斜了：

.. image:: http://openusd.org/images/tut_xforms_spin_tilted.gif

为了说明变换顺序的重要性，这里有一个变体，显示了如果我们通过交换 :usda:`xformOpOrder` 中的两个条目来翻转旋转顺序会得到什么：

.. code-block:: python

   def Step4A():
       stage = MakeInitialStage('Step4A.usda')
       stage.SetMetadata('comment', '步骤 4A：先添加旋转，然后倾斜')
       top = AddReferenceToGeometry(stage, '/Top')
       AddSpinSpline(top)
       AddTilt(top)
       stage.Save()

.. code-block:: usda

   ...
   uniform token[] xformOpOrder = ["xformOp:rotateZ:spin", "xformOp:rotateX:tilt"]
   ...

.. image:: http://openusd.org/images/tut_xforms_spin_tilted_flipped.gif

.. admonition:: 解释 :usda:`xformOpOrder`

   思考 xformOpOrder 的一种方式是，它描述了一系列要按顺序相对于局部坐标系应用的变换。

   .. list-table::
      :header-rows: 1

      * - 
        - 描述
        - :usda:`xformOpOrder`
      * - 第一个示例
        - 倾斜陀螺，然后在其倾斜轴上旋转
        - :usda:`["xformOp:rotateX:tilt", "xformOp:rotateZ:spin"]`
      * - 第二个示例
        - 旋转陀螺，然后在该坐标系中倾斜
        - :usda:`["xformOp:rotateZ:spin", "xformOp:rotateX:tilt"]`

这表明我们希望添加的另一个细节：进动。假设陀螺坐在表面上，重力的扭矩将引入进动，使旋转的主轴摆动。接触点的摩擦也会导致陀螺在表面上轻微移动。恢复原始的 :usda:`xformOpOrder`，我们可以用另外两个操作来模拟这些效果：

.. code-block:: python
   :caption: 步骤 5

   def AddOffset(top):
       top.AddTranslateOp(opSuffix='offset').Set(value=(0, 0.1, 0))

   def AddPrecession(top):
       precess = top.AddRotateZOp(opSuffix='precess')
       precessAttr = precess.GetAttr()
       typeName = str(precessAttr.GetTypeName())
       spline = Ts.Spline(typeName)
       spline.SetKnot(Ts.Knot(
           typeName = typeName,
           time = 0,
           value = 0,
           nextInterp = Ts.InterpLinear,
           ))
       spline.SetKnot(Ts.Knot(
           typeName = typeName,
           time = 192,
           value = 360,
           nextInterp = Ts.InterpLinear,
           ))
       precessAttr.SetSpline(spline)
   def Step5():
       stage = MakeInitialStage('Step5.usda')
       stage.SetMetadata('评论', '步骤 5：添加进动和偏移')
       top = AddReferenceToGeometry(stage, '/Top')
       AddPrecession(top)
       AddOffset(top)
       AddTilt(top)
       AddSpinSpline(top)
       stage.Save()

.. code-block:: usda
   :caption: Step5.usda

   #usda 1.0
   (
       "步骤 5：添加进动和偏移"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )
   
   def Xform "Top" (
       prepend references = @./top.geom.usd@
   )
   {
       float xformOp:rotateX:tilt = 12
       float xformOp:rotateZ:precess.spline = {
           0: 0; pre (0, 0); post linear,
           192: 360; post linear,
       }
       float xformOp:rotateZ:spin.spline = {
           loop: (0, 48, 0, 3, 360),
           0: 0; pre (0, 0); post linear,
       }
       double3 xformOp:translate:offset = (0, 0.1, 0)
       uniform token[] xformOpOrder = ["xformOp:rotateZ:precess", "xformOp:translate:offset", "xformOp:rotateX:tilt", "xformOp:rotateZ:spin"]
   }   

这是结果：

.. image:: http://openusd.org/images/tut_xforms_spin_precession.gif

总结：我们使用样条来动画化运动，并仔细排序变换以以相对简单的方式表达具有进动和平移的旋转运动。USD 使用插值来重建操作的中间值，然后计算组合变换。

使用层偏移重新计时动画
**************************************

在上述场景中，我们在添加动画之前引用了静态几何体，但也可以引用包含其自身动画的文件。

在引用动画时，可以使用 :ref:`层偏移 <glossary:Layer Offset>` 对时间线应用简单的缩放和偏移操作。

在这里，我们将上述动画引用 3 次，为每个动画添加不同的 +X 平移。第一个陀螺没有层偏移；第二个有 +96 帧偏移（导致它相位差 180 度），第三个陀螺有 0.25 的缩放（导致其动画以 4 倍速率播放）。

.. code-block:: python
   :caption: 步骤 6

   def Step6():
       # 使用来自步骤 5 的动画层
       anim_layer_path = './Step5.usda'
   
       stage = MakeInitialStage('Step6.usda')
       stage.SetMetadata('comment', '步骤 6：层偏移和动画')
   
       left = UsdGeom.Xform.Define(stage, '/Left')
       left_top = UsdGeom.Xform.Define(stage, '/Left/Top')
       left_top.GetPrim().GetReferences().AddReference(
           assetPath = anim_layer_path,
           primPath = '/Top')
   
       middle = UsdGeom.Xform.Define(stage, '/Middle')
       middle.AddTranslateOp().Set(value=(2, 0, 0))
       middle_top = UsdGeom.Xform.Define(stage, '/Middle/Top')
       middle_top.GetPrim().GetReferences().AddReference(
           assetPath = anim_layer_path,
           primPath = '/Top',
           layerOffset = Sdf.LayerOffset(offset=96))
   
       right = UsdGeom.Xform.Define(stage, '/Right')
       right.AddTranslateOp().Set(value=(4, 0, 0))
       right_top = UsdGeom.Xform.Define(stage, '/Right/Top')
       right_top.GetPrim().GetReferences().AddReference(
           assetPath = anim_layer_path,
           primPath = '/Top',
           layerOffset = Sdf.LayerOffset(scale=0.25))
   
       stage.Save()

.. code-block:: usda
   :caption: Step6.usda

   #usda 1.0
   (
       "步骤 6：层偏移和动画"
       endTimeCode = 192
       startTimeCode = 1
       upAxis = "Z"
   )
   
   def Xform "Left"
   {
       def Xform "Top" (
           prepend references = @./Step5.usda@</Top>
       )
       {
       }
   }
   
   def Xform "Middle"
   {
       double3 xformOp:translate = (2, 0, 0)
       uniform token[] xformOpOrder = ["xformOp:translate"]
   
       def Xform "Top" (
           prepend references = @./Step5.usda@</Top> (offset = 96)
       )
       {
       }
   }
   
   def Xform "Right"
   {
       double3 xformOp:translate = (4, 0, 0)
       uniform token[] xformOpOrder = ["xformOp:translate"]
   
       def Xform "Top" (
           prepend references = @./Step5.usda@</Top> (scale = 0.25)
       )
       {
       }
   }

.. image:: http://openusd.org/images/tut_xforms_spin_offsets.gif

也许令人惊讶的是，这个 GIF 不能干净地循环。让我们看看原因。这里有几件事需要注意，说明了时间样本和层偏移的工作原理：

    * 层偏移（表示为 :usdcpp:`SdfLayerOffset`）表示在将数据从层带到舞台时应用于样本时间的缩放和偏移。对于给定样本，:math:`stageTime = layerTime * scale + offset`。

       ..

    * 具有 +96 偏移的中间陀螺，直到左侧陀螺（没有偏移）之后 96 帧才开始旋转。原因是我们没有指定任何样条外推，因此在样条结点覆盖的时间范围之外，保持最近的样本值。在这种情况下，需要 96 帧才能到达第一个结点并开始旋转。

       ..

    * 右侧陀螺快速旋转（4 倍速率）然后停止。其引用上的 0.25 缩放已"缩小"其时间线，因此它快速播放完毕。在前 48 帧（== 192 帧 * 0.25）之后，没有更多的结点且未指定后外推，因此再次保持值并停止旋转。如果您在 :program:`usdview` 中检查 :sdfpath:`/Right/Top` 的 :mono:`xformOp:rotateZ:spin` 属性样条，在 48 帧之后，样条保持等于最后一个结点值的"保持"常数值。

      .. image:: http://openusd.org/images/tut_xforms_step6_usdview.png

    * 为了将陀螺排成一行，我们在每个陀螺上使用父 :usda:`Xform` 图元，并在那里设置平移。如果我们直接引用 :usda:`Top` 并将平移添加到 :usda:`xformOpOrder`，我们将冒着替换（或与底层 :usda:`xformOpOrder` 不同步）的风险并丢失其动画。通过使用单独的枢轴，我们避免了这一点。然而，值得注意的是，在生产管线中，大多数资产不包含动画根变换，因此这不是必要的。

       ..

    * 在添加引用时，我们必须指定 :mono:`primPath`。这是因为我们在创建 :filename:`Step5.usda` 时没有设置 :usda:`defaultPrim` 元数据；如果我们这样做了，就不需要 :mono:`primPath`。

总结来说，层偏移旨在支持重新计时动画的简单情况。对于更复杂的场景，USD 支持更强大（相应地也更复杂）的 :ref:`值剪辑 <glossary:Value Clips>` 概念。

.. _tutxforms-extrapolation:

使用外推扩展样条
************************************

在上一步中，我们注意到陀螺在到达最后一个结点后停止旋转。如前所述，样条支持外推，因此我们可以使用它来让陀螺持续旋转。

我们对设置 :mono:`xformOp:rotateZ:spin` 属性样条的方式进行小幅更改，通过将样条的后外推设置为 :mono:`Ts.ExtrapLoopRepeat`。此外推模式将永远重复整个样条，并使用第一个和最后一个结点之间的差异自动计算循环之间的偏移。

.. code-block:: python
    :caption: 步骤 7 AddSpinSplineWithExtrapolation()

    def AddSpinSplineWithExtrapolation(top):
        spin = top.AddRotateZOp(opSuffix='spin')
        spinAttr = spin.GetAttr()
        typeName = str(spinAttr.GetTypeName())
        spline = Ts.Spline(typeName)
        spline.SetKnot(Ts.Knot(
            typeName = typeName,
            time = 0,
            value = 0,
            nextInterp = Ts.InterpLinear,
            ))
        spline.SetKnot(Ts.Knot(
            typeName = typeName,
            time = 48,
            value = 360,
            nextInterp = Ts.InterpCurve,
            ))
        spline.SetPostExtrapolation(Ts.Extrapolation(Ts.ExtrapLoopRepeat))
        spinAttr.SetSpline(spline)

我们对设置进动的方式进行类似更改，以确保此动画也重复。

.. code-block:: python
    :caption: 步骤 7 AddPrecessionWithExtrapolation()

    def AddPrecessionWithExtrapolation(top):
        precess = top.AddRotateZOp(opSuffix='precess')
        precessAttr = precess.GetAttr()
        typeName = str(precessAttr.GetTypeName())
        spline = Ts.Spline(typeName)
        spline.SetKnot(Ts.Knot(
            typeName = typeName,
            time = 0,
            value = 0,
            nextInterp = Ts.InterpLinear,
            ))
        spline.SetKnot(Ts.Knot(
            typeName = typeName,
            time = 192,
            value = 360,
            nextInterp = Ts.InterpLinear,
            ))
        spline.SetPostExtrapolation(Ts.Extrapolation(Ts.ExtrapLoopRepeat))    
        precessAttr.SetSpline(spline)  

然后，我们使用这些新的样条配置创建动画层，并重复上一步中使用不同层偏移引用动画层 3 次的代码。

.. code-block:: python
    :caption: 步骤 7

    def Step7():
        # 创建使用样条外推的动画层
        stage = MakeInitialStage('Step7ref.usda')
        stage.SetMetadata('comment', '步骤 7（参考）：添加样条外推')
        top = AddReferenceToGeometry(stage, '/Top')
        AddPrecessionWithExtrapolation(top)
        AddOffset(top)
        AddTilt(top)
        AddSpinSplineWithExtrapolation(top)
        stage.Save()

        # 使用配置为使用样条外推的动画层
        anim_layer_path = './Step7ref.usda'

        stage = MakeInitialStage('Step7.usda')
        stage.SetMetadata('comment', '步骤 7：样条外推')

        left = UsdGeom.Xform.Define(stage, '/Left')
        left_top = UsdGeom.Xform.Define(stage, '/Left/Top')
        left_top.GetPrim().GetReferences().AddReference(
            assetPath = anim_layer_path,
            primPath = '/Top')

        middle = UsdGeom.Xform.Define(stage, '/Middle')
        middle.AddTranslateOp().Set(value=(2, 0, 0))
        middle_top = UsdGeom.Xform.Define(stage, '/Middle/Top')
        middle_top.GetPrim().GetReferences().AddReference(
            assetPath = anim_layer_path,
            primPath = '/Top',
            layerOffset = Sdf.LayerOffset(offset=96))

        right = UsdGeom.Xform.Define(stage, '/Right')
        right.AddTranslateOp().Set(value=(4, 0, 0))
        right_top = UsdGeom.Xform.Define(stage, '/Right/Top')
        right_top.GetPrim().GetReferences().AddReference(
            assetPath = anim_layer_path,
            primPath = '/Top',
            layerOffset = Sdf.LayerOffset(scale=0.25))

        stage.Save()

如果您在 :program:`usdview` 中打开 :filename:`Step7.usda` 并播放动画，陀螺将持续旋转直到舞台的结束时间码。您可以将此与 :filename:`Step6.usda` 中的动画进行比较，以查看外推发生的位置。例如，如果您检查 :sdfpath:`/Right/Top` 的 :mono:`xformOp:rotateZ:spin` 属性样条，您会注意到在 :filename:`Step7.usda` 中，样条现在在时间码 48 之后持续重复，而在 :filename:`Step6.usda` 中样条不重复。

.. image:: http://openusd.org/images/tut_xforms_step7_usdview.png

有关不同外推模式的更多详细信息，请参阅 :usdcpp:`TsSpline`。

我们以以上场景的路径追踪渲染结束本教程，这说明不同的旋转速率产生相应程度的运动模糊。

.. image:: http://openusd.org/images/tut_xforms_spin_render.png
