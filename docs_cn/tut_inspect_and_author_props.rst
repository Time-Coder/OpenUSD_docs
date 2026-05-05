.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst

===================================
检查和创作特性
===================================

在本教程中，我们查看在 :doc:`Hello World <tut_helloworld>` 教程中创建的图元上包含几何数据的特性。本练习的起始层是 :filename:`extras/usd/tutorials/authoringProperties/HelloWorld.usda`。

本教程可在 :filename:`extras/usd/tutorials/authoringProperties/authorProperties.py` 中获得。您可以在 Python 中跟随此脚本。

教程
********

#. 打开舞台并获取舞台上定义的图元。

   .. code-block:: python

      from pxr import Usd, Vt
      stage = Usd.Stage.Open('HelloWorld.usda')
      xform = stage.GetPrimAtPath('/hello')
      sphere = stage.GetPrimAtPath('/hello/world')

#. 列出每个图元上的可用特性名称。

   .. code-block:: pycon

      >>> xform.GetPropertyNames()
      ['proxyPrim', 'purpose', 'visibility', 'xformOpOrder']
      >>> sphere.GetPropertyNames()
      ['doubleSided', 'extent', 'orientation', 'primvars:displayColor',
      'primvars:displayOpacity', 'proxyPrim', 'purpose', 'radius',
      'visibility', 'xformOpOrder']
   
#. 读取球体图元上的 extent 属性。

   .. code-block:: pycon

      >>> extentAttr = sphere.GetAttribute('extent')
      >>> extentAttr.Get()
      Vt.Vec3fArray(2, (Gf.Vec3f(-1.0, -1.0, -1.0), Gf.Vec3f(1.0, 1.0, 1.0)))

   这返回一个 2x3 数组，包含球体的轴对齐、对象空间范围的端点，正如该属性的*后备*值所预期的那样。当场景描述中没有创作关于其值的意见时，属性具有后备值。鉴于球体 :usda:`radius` 的后备值为 1.0，:usda:`extent` 的这个后备值是合理的。

   不带参数调用 :python:`Usd.Attribute.Get()` 会返回属性在 :usdcpp:`默认时间 <UsdTimeCode::Default>` 的值。属性也可以有时间采样值。例如，我们可以通过为 :python:`UsdGeom.Mesh` 的 :usda:`points` 属性提供时间采样值来创建动画变形对象。（参见 :doc:`tut_end_to_end` 了解此管线的模拟操作）。
      
   .. admonition:: API 提示

      :usdcpp:`UsdPrim::GetPropertyNames` 演示了我们可以按名称获取特性。在实践中，要迭代图元的特性，通常更方便使用 :usdcpp:`UsdPrim::GetProperties` 、:usdcpp:`UsdPrim::GetAttributes` 或 :usdcpp:`UsdPrim::GetRelationships` 之一。这些返回 :usdcpp:`UsdProperty` 、:usdcpp:`UsdAttribute` 和 :usdcpp:`UsdRelationship` 对象，您可以直接操作它们。

#. 将球体的半径设置为 2。

   由于几何范围不会自动重新计算，我们还必须更新球体的范围以反映其新大小。请参阅 `此处的更多详细信息 <api/class_usd_geom_boundable.html#details>`_。

   .. code-block:: pycon

      >>> radiusAttr = sphere.GetAttribute('radius')
      >>> radiusAttr.Set(2)
      True
      >>> extentAttr.Set(extentAttr.Get() * 2)
      True

   与 :code:`Get()` 一样，使用值参数但不带时间参数调用 :code:`Set()` 会在默认时间创作值。生成的场景描述是：

   .. code-block:: pycon

      >>> print(stage.GetRootLayer().ExportToString())
      #usda 1.0
      
      def Xform "hello"
      {
          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              double radius = 2
          }
      }

#. 在球体上创作 displayColor。

   与 :doc:`tut_helloworld_redux` 一样，我们可以使用 :code:`UsdGeom` 模式 API 来实现。这种方法的一个好处是一级 API 隐藏了属性的原始名称是 :usda:`primvars:displayColor` 的事实。这使得客户端代码无需知道该细节。

   .. code-block:: pycon

      >>> from pxr import UsdGeom
      >>> sphereSchema = UsdGeom.Sphere(sphere)
      >>> color = sphereSchema.GetDisplayColorAttr()
      >>> color.Set([(0,0,1)])
      True

   请注意，颜色值是三元组的向量。这是因为 primvars:displayColor 属性可以表示整个图元的单一颜色，或每个图元元素（例如网格面）的颜色。生成的场景描述是：

   .. code-block:: pycon

      >>> print(stage.GetRootLayer().ExportToString())
      #usda 1.0

      def Xform "hello"
      {
          def Sphere "world"
          {
              float3[] extent = [(-2, -2, -2), (2, 2, 2)]
              color3f[] primvars:displayColor = [(0, 0, 1)]
              double radius = 2
          }
      }

#. 保存您的编辑。
   
   .. code-block:: pycon

       >>> stage.GetRootLayer().Save()

#. 这是 usdview 中的结果。

   .. image:: http://openusd.org/images/tut_inspect_and_author_props_usdview.png
   
   相机自动框选几何体，但我们可以通过在属性浏览器中检查其属性来看到球体比上一个教程中更大。

.. admonition:: 进一步阅读
   
   * :usdcpp:`UsdProperty` 提供访问创作和查询特性及其公共元数据的功能
   
   * :usdcpp:`UsdAttribute` 通过特定 API 细化 UsdProperty，用于时间采样访问类型化属性数据
   
   * :usdcpp:`UsdRelationship` 通过 API 细化 UsdProperty，以 target 其他图元和特性，并通过关系链稳健地解析这些 target。
   
   * 默认情况下，特性按字典顺序排序，但可以使用 :usdcpp:`UsdPrim::SetPropertyOrder` 显式排序特性。
   

  
