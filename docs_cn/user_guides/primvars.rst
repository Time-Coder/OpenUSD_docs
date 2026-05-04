.. include:: ../rolesAndUtils.rst

.. _primvars:

########
Primvars
########

Primvar 是一种特殊类型的属性，可以在几何图元的表面/体积上插值属性的值。Primvars 最常用于向着色器/材质传达每图元覆盖以进行渲染（例如，为表面提供纹理坐标），但可以在需要表面或体积变化信号的任何地方使用。

.. _primvar_interpolation_modes:

***************************
Primvar 插值模式
***************************

USD 目前支持五种 primvar 插值模式：

* constant（常量）
* uniform（统一）
* varying（变化）
* vertex（顶点）
* faceVarying（面变化）

每种插值模式在下面更详细地描述。提供示例场景，使用由两个四边形组成的 Mesh Gprim，以及 displayColor 的 primvar，以帮助通过 Hydra/Storm 可视化插值模式（屏幕截图来自 usdview）。

.. _primvar_constant_interpolation:

常量插值
======================

在整个图元表面/体积上指定 :ref:`单个元素 <primvar_element_size>`。请注意，您仍然需要为 primvar 提供一个数组（包含单个元素）。

在我们的示例中，我们使用具有单个颜色的数组创作 :mono:`displayColor` primvar，Hydra/Storm 使用单一颜色渲染所有网格面。

.. code-block:: usda

    #usda 1.0
    (
    )

    def Mesh "constant"
    {
       float3[] extent = [(-1, 0, 0), (1, 1, 0)]
       point3f[] points = [(-1, 0, 0), (-1, 1, 0), (0, 1, 0), (0, 0, 0), (1, 1, 0), (1, 0, 0)]
       int[] faceVertexCounts = [4, 4]
       int[] faceVertexIndices = [3, 2, 1, 0, 5, 4, 2, 3]
      
       color3f[] primvars:displayColor = [(1, 0, 0)] (
           interpolation = "constant"
       )
      
       double3 xformOp:translate = (0, 0, -10)
       uniform token[] xformOpOrder = ["xformOp:translate"] 
    }

.. image:: primvar_constant_interpolation.png
    :width: 600
    :alt: 具有常量插值 primvar 的网格

.. _primvar_uniform_interpolation:

统一插值
=====================

:ref:`一个元素 <primvar_element_size>` 在图元表面/体积的每个补丁段上保持不变。对于网格图元，为网格的每个面提供一个具有单个元素的数组。对于曲线图元，为每个曲线段提供一个具有单个元素的数组（如 :usdcpp:`UsdGeomBasisCurves -- Primvar Interpolation <UsdGeomBasisCurves>` 中所述）。

数组中的元素必须与图元段的数量和顺序匹配。对于 Mesh 图元，primvar 数组必须具有与 Mesh 的 :mono:`faceVertexCounts` 数组相同数量和顺序的元素。

在我们具有两个面（四边形）的示例网格中，我们为 :mono:`displayColor` primvar 创作一个具有两种颜色的数组，并且 primvar 为每个面指定适当的颜色。

.. code-block:: usda

    #usda 1.0
    (
    )

    def Mesh "uniform"
    {
        float3[] extent = [(-1, 0, 0), (1, 1, 0)]
        point3f[] points = [(-1, 0, 0), (-1, 1, 0), (0, 1, 0), (0, 0, 0), (1, 1, 0), (1, 0, 0)]
        int[] faceVertexCounts = [4, 4]
        int[] faceVertexIndices = [3, 2, 1, 0, 5, 4, 2, 3]
        
        color3f[] primvars:displayColor = [(1, 0, 0), (0,0,1)] (
            interpolation = "uniform"
        )
        
        double3 xformOp:translate = (0, 0, -10)
        uniform token[] xformOpOrder = ["xformOp:translate"]  
    }

.. image:: primvar_uniform_interpolation.png
    :width: 600
    :alt: 具有统一插值 primvar 的网格

.. _primvar_vertex_interpolation:

顶点插值
====================

:ref:`元素 <primvar_element_size>` 通过应用表面或曲线基函数进行插值。

对于 Mesh 图元，您将提供一个 primvar 数组，其中网格的每个点有一个元素，primvar 数组的顺序与 Mesh :mono:`points` 数组的顺序匹配。

.. note::

    网格根据连接成边和面的点定义。许多对网格的引用使用术语"vertex"代替或与"points"互换使用，而有些使用"vertex"来指代定义面的"face-vertices"。为了避免混淆，故意避免使用术语"vertex"，而 favor "point"或"face vertex"。

对于 BasisCurves，您将提供一个 primvar 数组，其中曲线的每个点有一个元素，与图元的 :mono:`points` 数组的顺序匹配。

在我们具有两个面的示例 Mesh 中，我们创作一个具有六种颜色的数组（与 Mesh :mono:`points` 数组计数和顺序匹配）。Hydra/Storm 渲染 Mesh，顶点插值从 (-1,0,0) 的红色到 (1,1,0) 的蓝色。

.. code-block:: usda

    #usda 1.0
    (
    )

    def Mesh "vertex"
    {
        float3[] extent = [(-1, 0, 0), (1, 1, 0)]
        point3f[] points = [(-1, 0, 0), (-1, 1, 0), (0, 1, 0), (0, 0, 0), (1, 1, 0), (1, 0, 0)]
        int[] faceVertexCounts = [4, 4]
        int[] faceVertexIndices = [3, 2, 1, 0, 5, 4, 2, 3]
        
        color3f[] primvars:displayColor = [(1, 0, 0), (0.75,0,0), (0.5,0,0.25), (0.25,0,0.5), (0,0,1), (0,0,0.75)] (
            interpolation = "vertex"
        )
        
        double3 xformOp:translate = (0, 0, -10)
        uniform token[] xformOpOrder = ["xformOp:translate"]  
    }

.. image:: primvar_vertex_interpolation.png
    :width: 600
    :alt: 具有顶点插值 primvar 的网格


.. _primvar_varying_interpolation:

变化插值
=====================

:ref:`元素 <primvar_element_size>` 使用线性基函数在每个表面补丁或曲线段上插值。双线性或重心插值分别用于在四边形表面补丁或三角化网格面上插值。线性插值用于在曲线段上插值。

对于 Mesh 图元，您将提供一个 primvar 数组，其中网格的每个点有一个元素，primvar 数组的顺序与 Mesh :mono:`points` 数组的顺序匹配。使用变化插值为网格点设置颜色元素类似于在游戏引擎中设置"顶点颜色"。

对于 BasisCurves，您将为每个曲线段提供一个具有两个元素的 primvar 数组。段的数量将取决于曲线类型、环绕（周期性）和 :mono:`curveVertexCounts` 值，如 :usdcpp:`UsdGeomBasisCurves -- Primvar Interpolation <UsdGeomBasisCurves>` 中的表中所述。

在我们具有两个面的示例 Mesh 中，我们创作一个具有六种颜色的数组（与 Mesh :mono:`points` 数组计数和顺序匹配）。Hydra/Storm 渲染 Mesh，变化插值从 (-1,0,0) 的红色到 (1,1,0) 的蓝色。

.. code-block:: usda

    #usda 1.0
    (
    )

    def Mesh "varying"
    {
        float3[] extent = [(-1, 0, 0), (1, 1, 0)]
        point3f[] points = [(-1, 0, 0), (-1, 1, 0), (0, 1, 0), (0, 0, 0), (1, 1, 0), (1, 0, 0)]
        int[] faceVertexCounts = [4, 4]
        int[] faceVertexIndices = [3, 2, 1, 0, 5, 4, 2, 3]
        
        color3f[] primvars:displayColor = [(1, 0, 0), (0.75,0,0), (0.5,0,0.25), (0.25,0,0.5), (0,0,1), (0,0,0.75)] (
            interpolation = "varying"
        )
        
        double3 xformOp:translate = (0, 0, -10)
        uniform token[] xformOpOrder = ["xformOp:translate"]  
    }

.. image:: primvar_varying_interpolation.png
    :width: 600
    :alt: 具有变化插值 primvar 的网格
