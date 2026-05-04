.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst             

==================
遍历舞台
==================

本教程涵盖用于遍历 :usdcpp:`UsdStage` 上组合图元的 API。这是实现成像客户端、USD 导入器到其他 DCC 应用程序等的典型模式。我们将使用在 :doc:`tut_referencing_layers` 中生成的层。您将需要引用层 :filename:`HelloWorld.usda` 和引用层 :filename:`RefExample.usda`，它们位于 :filename:`USD/extras/usd/tutorials/traversingStage` 文件夹中。请将该文件夹复制到工作目录并使其内容可写。


#. 在 usdview 中打开 RefExample.usda 并通过按 :kbd:`i` 或 :menuselection:`Window --> Interpreter` 菜单项调出解释器。

#. 解释器有一个内置的 :python:`usdviewApi` 对象，其中包含许多用于处理 usdview 及其打开的 :usdcpp:`UsdStage` 的便利变量和函数。

   最简单的开始方式是使用 :python:`Usd.Stage.Traverse()`；这是一个生成器，以深度优先遍历顺序从舞台生成图元。

   .. code-block:: pycon 

      >>> [x for x in usdviewApi.stage.Traverse()]
      [Usd.Prim(</refSphere>), Usd.Prim(</refSphere/world>),
       Usd.Prim(</refSphere2>), Usd.Prim(</refSphere2/world>)]

   您可以像任何其他 Python 生成器一样进行过滤：
   
   .. code-block:: pycon

      >>> [x for x in usdviewApi.stage.Traverse() if UsdGeom.Sphere(x)]
      [Usd.Prim(</refSphere/world>), Usd.Prim(</refSphere2/world>)]

#. 对于更复杂的遍历，:python:`Usd.PrimRange()` 公开了前序和后序图元访问。

   .. code-block:: pycon

      >>> primIter = iter(Usd.PrimRange.PreAndPostVisit(usdviewApi.stage.GetPseudoRoot()))
      >>> for x in primIter: print(x, primIter.IsPostVisit())
      Usd.Prim(</>) False
      Usd.Prim(</refSphere>) False
      Usd.Prim(</refSphere/world>) False
      Usd.Prim(</refSphere/world>) True
      Usd.Prim(</refSphere>) True
      Usd.Prim(</refSphere2>) False
      Usd.Prim(</refSphere2/world>) False
      Usd.Prim(</refSphere2/world>) True
      Usd.Prim(</refSphere2>) True
      Usd.Prim(</>) True

#. :python:`Usd.PrimRange` 还提供图元标志谓词。实际上，:python:`Usd.Stage.Traverse()` 确实是一个便利方法，它对组合场景图中所有 active、defined、loaded 和 concrete 的图元执行前序访问。

   在 :doc:`tut_referencing_layers` 中，我们提到了图元被 defined 的含义，即它由 def 而不是 over 支持。loaded 和 concrete 的概念分别与负载（除非明确请求，否则场景描述不会跨其组合的组合边界）和类（抽象图元，其意见适用于所有继承自它们的图元）相关。我们将在未来的教程中更深入地讨论这些运算符。在这里，我们使用 usdview 考虑激活/停用语义。

   在左侧的树视图中选择 refSphere2，并从菜单中选择 :menuselection:`Edit --> Deactivate`。结果应如下所示。

   .. image:: http://openusd.org/images/tut_traversing_stage_refexample.png

   您可以在解释器中检查 :ref:`会话层 <usdglossary-sessionlayer>` 的内容以查看创作的停用意见。

   .. code-block:: pycon

      >>> print(usdviewApi.stage.GetSessionLayer().ExportToString())
      #usda 1.0

      over "refSphere2" (
          active = false
      )
      {
      }

   在 USD 中，会话层保存当前工作会话的临时意见，用户不希望将这些意见提交到资产从而影响下游部门。

   现在 :code:`Traverse()` 将不会访问 refSphere2 或其任何命名空间子项，渲染器也不会绘制它。

   .. code-block:: pycon

      >>> [x for x in usdviewApi.stage.Traverse()]
      [Usd.Prim(</refSphere>), Usd.Prim(</refSphere/world>)]

   虽然我们仍然可以在舞台上看到 refSphere2 作为非活动图元，但其子项在组合场景图中不再有任何存在。我们可以使用 :code:`TraverseAll()` 获取未应用任何谓词的迭代器来验证这一点。

   .. code-block:: pycon

      >>> [x for x in usdviewApi.stage.TraverseAll()]
      [Usd.Prim(</refSphere>), Usd.Prim(</refSphere/world>),
       Usd.Prim(</refSphere2>)]

       


