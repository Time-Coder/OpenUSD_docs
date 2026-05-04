.. include:: ../rolesAndUtils.rst

.. _color_users_guide:

##################
颜色用户指南
##################

本指南描述了如何在 OpenUSD 中使用颜色和色彩空间。OpenUSD 提供指定色彩空间信息的方法，并支持一组标准的可互操作色彩空间以及自定义色彩空间。

本指南还旨在为用户提供色彩科学概念的坚实基础，以及在 OpenUSD 中处理颜色的实际实现细节，无论是在场景数据中还是通过 OpenUSD 的接口。它将导航颜色的复杂性，对于在 OpenUSD 内容中使用颜色或与 OpenUSD 接口的工具和渲染器中进行颜色配置的用户感兴趣。

开发人员还可以使用本指南以及 `颜色程序员指南 <../api/_page__color__programmers__guide.html>`__ 来了解如何将 OpenUSD 颜色功能集成到他们的渲染器或工具中。

.. contents:: 目录
    :local:
    :depth: 2

.. _color_working_with_color_in_usd:

*****************************
在 OpenUSD 中使用颜色
*****************************

在 OpenUSD 中使用可渲染场景数据时，为了确保一致且准确的颜色，OpenUSD 允许使用和定义 :ref:`色彩空间 <color_what_is_a_color_space>`。有两个区域可能需要指定色彩空间信息：

1. 对于场景参考颜色。

   "场景参考"意味着为任何创作的颜色属性或标识纹理或其他外部含色资产的资产路径指定*源色彩空间*。

   USD 提供 API 模式，用于在图元上创作源色彩空间信息，以及指定每属性色彩空间信息的方法。下面 :ref:`color_working_with_color_space_schemas` 中提供了更多详细信息。

2. 对于涉及颜色的渲染/照明计算。

   USD 提供一种方法来配置渲染器应用于渲染/照明计算的色彩空间，通过 :usda:`RenderSettings.renderingColorSpace` 属性。有关使用 RenderSettings 的更多详细信息，请参阅 :ref:`RenderSettings_renderingColorSpace` 和 :ref:`UsdRender 模式 <usdRender_overview>`。

OpenUSD 支持的色彩空间
=================================

OpenUSD、`MaterialX <https://materialx.org/>`__ 和 `OCIO <https://opencolorio.org/>`__ 共同同意了一组标准的可互操作色彩空间，OpenUSD 提供提供额外自定义色彩空间的方法。标准色彩空间及其 OpenUSD token 是：

.. _color_space_table:

.. list-table:: 
   :header-rows: 1

   * - | 色彩空间
       |
     - | OpenUSD token 
       | （格式为：transfer_colorPrimaries_imageState）
     - | 规范或其他参考
       |
   * - ACEScg
     - lin_ap1_scene
     - | Academy Color Encoding System 中使用的广色域色彩空间。
       | 参见：https://docs.acescentral.com/specifications/acescg/
   * - ACES2065-1
     - lin_ap0_scene
     - https://doi.org/10.5594/SMPTE.ST2065-1.2021
   * - Linear Rec.709 (sRGB)
     - lin_rec709_scene
     - 参见中描述的原色：https://www.itu.int/rec/R-REC-BT.709
   * - Linear P3-D65
     - lin_p3d65_scene
     - | 参见标准化为数字相机倡议参考投影仪标准最小色域的 primaries `SMPTE RP 431-2 <https://pub.smpte.org/pub/rp431-2/rp0431-2-2011.pdf>`__
   * - Linear Rec.2020
     - lin_rec2020_scene
     - 参见中描述的原色：https://www.itu.int/rec/R-REC-BT.2020
   * - Linear Adobe RGB
     - lin_adobergb_scene
     - N/A     
   * - CIE XYZ-D65
     - lin_ciexyzd65_scene
     - | 参见 `CIE 015:2018 - Colorimetry, 4th edition <https://store.accuristech.com/cie/standards/cie-015-2018?product\_id=2025773>`__ 
       | 和 `<https://doi.org/10.5594/SMPTE.ST2065-1.2021>`__  
   * - sRGB Encoded Rec.709 (sRGB)
     - srgb_rec709_scene
     - https://www.colour-science.org/posts/srgb-eotf-pure-gamma-22-or-piece-wise-function/
   * - Gamma 2.2 Encoded Rec.709
     - g22_rec709_scene
     - 参见中描述的原色：https://www.itu.int/rec/R-REC-BT.709
   * - Gamma Encoded 1.8 Rec.709
     - g18_rec709_scene
     - 参见中描述的原色：https://www.itu.int/rec/R-REC-BT.709
   * - sRGB Encoded AP1
     - srgb_ap1_scene
     - 参见中描述的原色：https://docs.acescentral.com/specifications/acescg/
   * - Gamma Encoded 2.2 AP1
     - g22_ap1_scene
     - 参见中描述的原色：https://docs.acescentral.com/specifications/acescg/
   * - sRGB Encoded P3-D65
     - srgb_p3d65_scene
     - | 这是 Apple Display P3 色彩空间的场景参考版本，与 Linear P3-D65 相同，但 sRGB 编码
   * - Gamma 2.2 Encoded AdobeRGB
     - g22_adobergb_scene
     - 参见 ICC 配置文件：https://www.adobe.com/digitalimag/adobergb.html          
   * - Data
     - data
     - | 此 designation 表示它描述的资产实际上不是颜色数据（例如，用于表示法线或体积贴图等的图像文件格式），并且不应执行数据的颜色转换。          
   * - Unknown
     - unknown
     - | 此 designation 表示色彩空间未知（例如，图像文件是在未保存色彩空间信息或提供不正确色彩空间信息的工具中创建的）。

为了与旧资产向后兼容，OpenUSD 还提供"Raw"（raw）和"Identity"（identity）色彩空间 designation，它们等价于 :ref:`"Data" <color_space_table>` 和 :ref:`"Unknown" <color_space_table>` designation。

有关这些色彩空间的更多详细信息，请参阅 `纹理资产和 CG 渲染的色彩空间编码 <https://github.com/AcademySoftwareFoundation/ColorInterop/blob/main/Recommendations/01_TextureAssetColorSpaces/TextureAssetColorSpaces.md#summary-table--overview-of-the-recommendations>`__。

.. _color_working_with_color_space_schemas:

使用色彩空间模式
================================

OpenUSD 提供 **ColorSpaceAPI** 模式，用于为颜色属性或外部含色资产指定源色彩空间。

要指定源色彩空间，请应用 ColorSpaceAPI 模式并将 :usda:`colorSpace:name` 属性设置为适当的色彩空间 token。:usda:`colorSpace:name` 属性是应用于图元的统一值。

以下示例使用 ColorSpaceAPI 为 Shader 图元中的纹理资产设置源色彩空间。

.. code-block:: usda

    def Shader "usduvtexture1"
    (
        prepend apiSchemas = ["ColorSpaceAPI"]
    )
    {
        uniform token info:id = "UsdUVTexture"
        asset inputs:file = @./assetTexture.png@

        # 指定纹理的源色彩空间
        uniform token colorSpace:name = "srgb_p3d65_scene"

        # ... 省略其他着色器属性 ...
    }

这将为图元中的所有颜色属性和含色资产设置源色彩空间。如果您需要为特定属性提供更细粒度的源色彩空间详细信息，请为属性设置 :usda:`colorSpace` 元数据。

.. code-block:: usda

    def Material "NewMaterial"
    (
        prepend apiSchemas = ["ColorSpaceAPI"]
    )
    {
        uniform token colorSpace:name = "srgb_p3d65_scene"

        # diffuseColor 需要指定不同的色彩空间
        color3f inputs:diffuseColor = (0.2, 0.5, 0.8) (
            colorSpace = "srgb_rec709_scene"
        )
        # ...
    }   

您还可以使用 ColorSpaceAPI 以编程方式查询和设置色彩空间。例如，要查询上面"NewMaterial"示例中 :usda:`inputs:diffuseColor` 属性的色彩空间，您可以使用类似的 Python 代码。
