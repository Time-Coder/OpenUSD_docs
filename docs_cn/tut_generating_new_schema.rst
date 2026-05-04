.. include:: rolesAndUtils.rst

.. include:: tut_setup_version_badge.rst   

=============================
生成新模式类
=============================

.. note:: 配置环境
   
   处理 USD 中的模式生成有一些先决条件。
   
       * usdGenSchema（我们从 schema.usda 文件生成 C++ 类的工具）需要安装 `jinja2 模板替换模块 <https://github.com/mitsuhiko/jinja2>`_ 和 argparse 模块，并在您的 python syspath 中可用。如果在构建/安装 USD 时这些依赖项不可用，usdGenSchema 将不会被安装。
   
       * 确保您已正确设置 python 环境，以便它可以找到 USD python 模块。我们将使用 **USD_INSTALL_ROOT** 来指代您的 USD 构建的安装位置，这是在构建时使用 cmake 标志 **-DCMAKE_INSTALL_PREFIX** 确定的。

         .. list-table::
            :header-rows: 1

            * - 环境变量
              - 含义
              - 值
            * - PYTHONPATH
              - 这是 Python 用于查找模块的路径列表。
              - $PYTHONPATH:**USD_INSTALL_ROOT/lib/python/**

   有关更多信息，请参阅我们的 `高级构建配置 <https://github.com/PixarAnimationStudios/OpenUSD/blob/release/BUILDING.md>`_ 页面。

本教程中使用的文件可在 USD/extras/usd/examples/usdSchemaExamples/ 中找到。本教程的目标是向用户介绍各种类型的模式类，并提供生成、编译和使用它们的说明。有关模式类和 usdGenSchema 提供的自定义选项的详细说明，请参阅 `生成模式的 API 文档 <api/_usd__page__generating_schemas.html>`_

什么是模式类？
#######################

模式类只是 UsdPrim 的容器，它在底层场景图上提供一层特定的命名 API。USD 提供了一个名为 'usdGenSchema' 的代码生成器脚本，用于创建新的模式类。有关该脚本及其提供的所有选项的更多信息，请参阅下面的参考部分。

UsdModelAPI、UsdGeomImageable、UsdGeomMesh 等是使用该脚本生成的模式类的示例。在 USD/pxr/usd/lib/usd 下的 usdGeom、usdRi、usdShade 等中还有其他模式！

模式类的类型
#######################

*摘自* `API 文档 <api/_usd__page__generating_schemas.html>`_...

模式类分为以下两种类型：

    * **IsA 模式**

      IsA 模式除了提供对图元特性的接口外，还可以为图元赋予 typeName。每个 IsA 模式必须派生自核心类 UsdTyped，这是所有类型化模式的基类。此外，IsA 模式可以是具体的或非具体的。如果 IsA 模式的模式声明在其定义的 schema.usda 文件中既提供了模式的名称（带引号）又提供了 typeName，则该 IsA 模式将是具体的（或可实例化的）。非具体（抽象）IsA 模式仅提供模式的名称，因此无法实例化；非具体模式的存在是为了作为相关具体 IsA 模式集的超类。UsdGeomImageable 是非具体 IsA 模式的示例。UsdGeomScope 是具体、类型化的 IsA 模式的示例。

    * **API 模式** 

      API 模式提供对图元特性的接口，但不为底层图元指定 typeName。图元的特性包括其继承结构、属性、关系等。由于它不能提供 typeName，因此 API 模式被认为是非具体的。按照惯例，API 模式的 C++/python 类名必须以 "API" 结尾。在核心 USD 中，UsdModelAPI 是 API 模式的示例；UsdRiMaterialAPI 是我们的 RenderMan 模式模块中的示例，它从通用的 UsdShadeMaterial 类型化图元中添加/提取 RenderMan 特定的着色信息。同样按照惯例（usdGenSchema 可以提供帮助），"属于" API 模式的属性通常以模式的基本名称命名空间化，采用驼峰式命名。例如，UsdRiMaterialAPI::CreateSurfaceAttr() 将创建一个名为 outputs:ri:surface 的属性。API 模式分为以下两种子类型：

        * **非应用 API 模式** 

          如果 API 模式仅提供对某些核心元数据位的接口（如 UsdModelAPI，它设置模型种类，以及 UsdClipsAPI，它设置与值剪辑相关的元数据），或者如果没有记录在图元上应用 API 模式的用途（用于交换），我们将其设为非应用 API 模式。非应用 API 模式的示例包括 UsdModelAPI、UsdClipsAPI、UsdShadeConnectableAPI 和 UsdGeomPrimvarsAPI。通常，非应用 API 模式可以应用于任何图元类型（例如，UsdClipsAPI），或应用于已知的固定图元类型集，如 UsdShadeConnectableAPI 的情况，它仅适用于实现可连接行为的类型，如着色器和灯光。

        * **应用 API 模式** 

          如果需要记录和发现是否已将 API 模式应用于图元，我们将其设为应用 API 模式。应用模式会将其属性作为额外的内置属性赋予图元。为应用 API 模式自动生成公共 Apply() 方法。一旦将 API 模式应用于图元，prim.HasAPI<APISchemaType>() 将返回 true。必须通过调用 Apply() 方法将应用 API 模式应用于图元，以便在使用显式 bool 转换运算符转换为 bool 时，模式对象评估为 true。应用 API 模式的示例包括 UsdCollectionAPI、UsdGeomModelAPI 和 UsdGeomMotionAPI。所有 API 模式必须直接继承自 UsdAPISchemaBase，不能继承自其他模式。应用 API 模式进一步分为以下两类：

            * **单次应用 API 模式** 

              只能作为单个实例应用于图元的应用 API 模式。尽管 API 模式不能继承自其他 API 模式，但单次应用 API 模式可以将其他 API 模式包含为"内置"。单次应用 API 模式的示例包括 UsdGeomModelAPI 和 UsdGeomMotionAPI。

            * **多次应用 API 模式** 

              可以使用不同的*实例名称*在同一图元上多次应用的应用 API 模式。例如，UsdCollectionAPI，必须为图元拥有的每个集合应用一次。由此 API 模式实例化的属性以前缀为模式命名空间前缀后跟实例名称。在 schema.usda 中有特定的元数据用于标识多次应用模式的前缀，并且多次应用模式的属性应在没有任何前缀的情况下列出。

IsA 模式的定义在运行时发布到可内省的"模式定义注册表"中，核心 Usd 在执行属性值解析（即在给定 UsdTime 检索属性的值）时会咨询该注册表。这允许 IsA 模式为其属性提供*回退值*，即即使未创作任何值，属性也将具有的值。

API 模式的作者必须在创建时通过设置模式定义中的 token 值 customData 条目 'apiSchemaType' 来决定 API 模式的类型。它可以设置为 'nonApplied'、'singleApply' 或 'multipleApply' 之一。未指定时，API 模式的回退 *apiSchemaType* 为 'singleApply'。API 模式只能继承自具有匹配 *customData["apiSchemaType"]* 的其他兼容 API 模式，或直接继承自 "*/APISchemaBase*"。这由模式代码生成脚本 'usdGenSchema' 强制执行。*singleApply* 或 *multipleApply* 的 API 模式也在运行时填充 UsdSchemaRegistry，当正确应用于图元时，与图元的 IsA 类型一起生成图元的 :usdcpp:`UsdPrimTypeInfo`，这是一个完整的"类型签名"，用作检索图元的 :usdcpp:`UsdPrimDefinition` 的键，这是 USD 实际用于在属性值解析期间发现回退值（以及其他内容）的内容，因此通过应用 API 模式，可以为任何图元添加具有回退值的内置属性。

虽然我们在本教程中不会涉及，但您可以向任何生成的 IsA 或 API 模式添加自定义方法（我们已经为核心模式中的许多模式添加了这些方法），这些方法在您需要重新运行 usdGenSchema 时**将被保留**。自定义方法便于提供计算，或创作需要同时协调创作属性上多个值的操作。

模式生成先决条件
###############################

模式生成脚本 'usdGenSchema' 由 USD 层（通常命名为 schema.usda）驱动。每个 schema.usda 层必须满足以下要求，才能使生成的代码成功编译并与 USD 核心一起工作。

    * 必须将 libraryName 指定为层元数据。

    * usd/schema.usda 必须存在于层堆栈中，不一定是直接的 subLayer。

    * 模式 typenames 在所有库中必须是唯一的。

    * 属性名称和 token 必须是驼峰式命名的有效标识符。有关此规则的例外情况和 "useLiteralIdentifier" 元数据的使用，请参阅生成模式的详细文档。

在我们的示例中，我们将使用以下内容作为基础层（或起点）来创建新的模式类，以满足上述前两个要求。

.. code-block:: usda

    #usda 1.0
    (
        """ 此文件描述了使用 usdGenSchema 进行代码生成的示例模式。
        """
        subLayers = [
            # 要引用其他库的 schema.usda 文件中定义的模式类型，只需添加逗号分隔的行，形式为 @<library name>/schema.usda@。在此示例中，我们引用的是 'usd' 中的模式类型。如果您要添加 UsdGeom 模式类型的子类，您将使用 usdGeom/schema.usda。
            @usd/schema.usda@
        ]
    )
   
    over "GLOBAL" (
        customData = {
            string libraryName       = "usdSchemaExamples"
            string libraryPath       = "./"
            string libraryPrefix     = "UsdSchemaExamples"
        }
    ) { 
    }

示例类型化、非具体、IsA 模式
#######################################

一个简单的非具体 IsA 模式图元，具有一个属性和一个关系，如下所示。该模式*是*类型化的，但 "SimplePrim" 不能在 UsdStage 上实例化——它可能是其他具体模式的基类。

.. code-block:: usda

    class "SimplePrim" (
        doc = """无类型模式图元的示例。请注意，它没有指定 typeName"""
        # IsA 模式应派生自 </Typed>，它在子层 usd/schema.usda 中定义。
        inherits = </Typed>
        customData = {
            # 为 C++ 和 python 模式类提供不同的类名。这将以 libraryPrefix 为前缀。
            # 在这种情况下，类名变为 UsdSchemaExamplesSimple。
            string className = "Simple"
        }
    )  {
        int intAttr = 0 (
            doc = "回退值为 0 的整数属性。"
        )
        rel target (
            doc = """称为 target 的关系，可以指向另一个图元或属性"""
        )
    }

示例具体 IsA 模式
###########################

以下是类型化 IsA 模式类的示例。它派生自上面定义的非具体 </SimplePrim>，指定具体 typeName 'ComplexPrim' 并添加具有回退值的字符串属性。

.. code-block:: usda

    class ComplexPrim "ComplexPrim" (
        doc = """无类型 IsA 模式图元的示例"""
        # 继承自 simple.usda 中定义的 </SimplePrim>。
        inherits = </SimplePrim>
        customData = {
            string className = "Complex"
        }
    )  {
        string complexString = "somethingComplex"
    }

示例应用 API 模式
##########################

以下是一个简单的 API 模式示例，它提供用于操作三个自定义双精度值属性的 API。还要注意，API 模式与类型化模式的区别在于它们**必须**派生自 *APISchemaBase*。

.. code-block:: usda

    # API 模式仅提供对图元特性的接口。
    # 它们不允许指定 typeName。
    class "ParamsAPI" (
        # IsA 模式应派生自 </APISchemaBase>，它在子层 usd/schema.usda 中定义。
        inherits = </APISchemaBase>
        customData = {
            token apiSchemaType = "singleApply"
        }
    )
    {
        double params:mass (
            # 通知模式生成器创建 GetMassAttr() 而不是 GetParamsMassAttr() 方法
            customData = {
                string apiName = "mass"
            }
            doc = "表示质量的双精度值"
        )
        double params:velocity (
            customData = {
                string apiName = "velocity"
            }
            doc = "表示速度的双精度值"
        )
        double params:volume (
            customData = {
                string apiName = "volume"
            }
            doc = "表示体积的双精度值"
        )
    }

以上所有模式类都可在 extras/usd/examples/usdSchemaExamples/ 中的 schema.usda 文件中找到。您可以运行 usdGenSchema 来生成所有必要的文件。请参阅下面列出的生成（或编辑，如果已存在）的文件列表。

.. code-block:: console
   :caption: usdGenSchema 输出

   $ usdGenSchema schema.usda .

   Processing schema classes:
   SimplePrim, ComplexPrim, ParamsAPI
   Loading Templates
   Writing Schema Tokens:
           unchanged extras/usd/examples/usdSchemaExamples/tokens.h
           unchanged extras/usd/examples/usdSchemaExamples/tokens.cpp
           unchanged extras/usd/examples/usdSchemaExamples/wrapTokens.cpp
   Generating Classes:
           unchanged extras/usd/examples/usdSchemaExamples/simple.h
           unchanged extras/usd/examples/usdSchemaExamples/simple.cpp
           unchanged extras/usd/examples/usdSchemaExamples/wrapSimple.cpp
           unchanged extras/usd/examples/usdSchemaExamples/complex.h
           unchanged extras/usd/examples/usdSchemaExamples/complex.cpp
           unchanged extras/usd/examples/usdSchemaExamples/wrapComplex.cpp
           unchanged extras/usd/examples/usdSchemaExamples/paramsAPI.h
           unchanged extras/usd/examples/usdSchemaExamples/paramsAPI.cpp
           unchanged extras/usd/examples/usdSchemaExamples/wrapParamsAPI.cpp
           unchanged extras/usd/examples/usdSchemaExamples/plugInfo.json
   Generating Schematics:
           unchanged extras/usd/examples/usdSchemaExamples/generatedSchema.usda

构建模式
###################

您的 USD 安装位置包含一个构建目录，其中包含 USD 的构建结果以及为您的 USD 构建需要构建的所有依赖项的构建结果。要重新构建插件，只需转到 USD 构建目录的根目录（<install location>/build/USD）并运行：

.. code-block:: console
   :caption: 使用 cmake 构建插件

   cmake --build . --target install --config Release

使用模式类
########################
.. note:: 

    由于此模式是外部插件，因此在使用之前必须告诉 USD 构建在哪里找到它。可以通过以下方式完成：
      
    * 将 :filename:`PXR_PLUGINPATH_NAME` 环境变量设置为插件的 :filename:`resources` 目录的位置。例如，如果您从 USD 源代码树中构建 :filename:`usdSchemaExamples` 插件，则此位置将为 :filename:`<prefix>/share/usd/examples/plugin/usdSchemaExamples/resources`
   
    * 将 :filename:`usdSchemaExamples.so`（在 Windows 上为 :filename:`usdSchemaExamples.dll` 和 :filename:`.lib`）和 :filename:`usdSchemaExamples` 目录复制到 :filename:`<prefix>/plugin/usd`

    在 Windows 上从 Python 3.8+ 运行时，您可能会遇到 "ImportError DLL load failed"。这是由于 DLL 目录未添加到受信任位置，可以通过在导入之前手动添加 :filename:`resources` 目录来解决，使用 :mono:`os.add_dll_directory("/path/to/plugin/resources/directory")`。
   
创建一个名为 Test.usda 的 usd 文件，内容如下：

.. code-block:: usda
   :caption: Test.usda

   #usda 1.0
   
    def ComplexPrim "Complex"
    {
        string complexString = "a really complex string"
   	    int intAttr = 10
   	    add rel target = </Object>
    }
   
    def Xform "Object" (
        prepend apiSchemas = ["ParamsAPI"]
    )
    {
        custom double params:mass = 1.0;
        custom double params:velocity = 10.0;
        custom double params:volume = 4.0;
    }

您应该能够在 usdview 中加载上述 usda 文件而不会出现警告或错误。

.. image:: http://openusd.org/images/tut_generating_new_schema_usdview.png

C++ 示例
***********

以下 C++ 代码加载上述测试场景，构造模式图元并使用模式代码生成提供的 API。

.. code-block:: cpp
   :caption: 模式图元用法 C++ 示例

    UsdStageRefPtr stage = UsdStage::Open("/path/to/testenv/Test.usda");
   
    UsdPrim cp = stage->GetPrimAtPath("/Complex");
   
    UsdSchemaExamplesSimple simple(cp);
    UsdRelationship target = simple.GetTargetRel();
    UsdAttribute intAttr = simple.GetIntAttrAttr();
   
    UsdSchemaExamplesComplex complex(cp);
    std::cout << complex.GetComplexStringAttr().Get<string>() << std::endl;
   
    UsdPrim obj = stage->GetPrimAtPath("/Object");
    UsdSchemaExamplesParamsAPI paramsAPI = UsdSchemaExamplesParamsAPI::Apply(obj);
    assert(obj.HasAPI<UsdSchemaExamplesParamsAPI>());
    std::cout << "mass: " << paramsAPI.GetMassAttr().Get<double>() << std::endl;
    std::cout << "velocity: " << paramsAPI.GetVelocityAttr().Get<double>() << std::endl;
    std::cout << "volume: " << paramsAPI.GetVolumeAttr().Get<double>() << std::endl;

Python 示例
**************

以下 python 代码加载上述测试场景，构造模式图元并使用模式代码生成提供的 API。

.. code-block:: python
   :caption: Python 示例

   from pxr import Usd, UsdSchemaExamples
   stage = Usd.Stage.Open("Test.usda")
   cp = stage.GetPrimAtPath("/Complex")
   simple = UsdSchemaExamples.Simple(cp)
   target = simple.GetTargetRel()
   intAttr = simple.GetIntAttrAttr()
   complex = UsdSchemaExamples.Complex(cp)
   print('complexString: %s' % complex.GetComplexStringAttr().Get())
   obj = stage.GetPrimAtPath("/Object")
   paramsAPI = UsdSchemaExamples.ParamsAPI.Apply(obj)
   assert obj.HasAPI(UsdSchemaExamples.ParamsAPI)
   print('mass: %s' % paramsAPI.GetMassAttr().Get())
   print('velocity: %s' % paramsAPI.GetVelocityAttr().Get())
   print('volume: %s' % paramsAPI.GetVolumeAttr().Get())

无代码模式
****************

客户端还可以通过将给定模式的 *skipCodeGeneration* 元数据设置为 True 来选择不生成任何代码，从而**仅生成 generatedSchema.usda 和 plugInfo.json**，这是运行时模式注册的唯一必要产品。由于无代码模式不提供任何代码，因此客户端无需重新编译 USD 即可使用或更新这些模式。这种无代码模式的"动态"特性是使用无代码模式的主要动机。
