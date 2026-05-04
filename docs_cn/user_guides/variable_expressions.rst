.. include:: ../rolesAndUtils.rst

.. _variable_expressions:

########################
USD 变量表达式
########################

变量表达式是包含 USD 将在运行时评估的表达式的特殊格式字符串。表达式可以包含变量数据和逻辑，用于动态创建或更改 USD 场景中的值。使用变量表达式轻松配置场景，而无需进行大量场景数据修改。

变量表达式使用命名表达式变量，可以在层元数据中轻松定义和更改。表达式变量在层的"expressionVariables"字典元数据字段中定义。

变量表达式目前可用于：

- 资产路径（包括子层、引用和有效负载资产路径以及资产值属性和元数据）。
- 变体选择。

以下简单示例演示使用变量表达式指定引用路径和变体选择。ASSET_PATH 表达式变量设置为目录，然后在引用变量表达式中使用。类似地，定义 VARIANT_CHOICE 表达式变量，然后在用于选择变体的变量表达式中使用。

.. code-block:: usda

    #usda 1.0
    (
        expressionVariables = {
            # 定义可以根据需要更改的引用路径
            string ASSET_PATH = "/finalAssets/SetA"
            # 定义可以根据需要更改的表达式变量
            string VARIANT_CHOICE = "variantA"
        }
    )
    def "asset0" (
        # 使用变量表达式完成引用资产路径
        references = @`"${ASSET_PATH}/extraAssets.usda"`@</asset0>
    )
    {
    }

    def Xform "asset1" (
        variants = {
            # 使用变量表达式指定变体
            string displayVariantSet = "`${VARIANT_CHOICE}`"
        }
        prepend variantSets = "displayVariantSet"
    )
    {
        ...displayVariantSet 定义省略...
    }

.. _defining_expression_variables:

****************************************
在层中定义表达式变量
****************************************

将命名表达式变量添加到层中的"expressionVariables"字典元数据字段。表达式变量必须在舞台的根层或会话层上或在引用的 :ref:`layer stack <usdglossary-layerstack>` 的根层上创作。

.. code-block:: usda

    #usda 1.0
    (
        expressionVariables = {
            string VARIANT_CHOICE = "variantA"
            bool UseProxyModel = false
            int64 IDENTIFIER = 3254    
            string[] renderPassList = ["foreground", "background", "FX"]        
        }
    )

表达式变量当前可以设置为以下类型。

:usda:`string`
==============

字符串，在 USD 的 utf-8 文本格式 :filename:`usda` 中，由双引号或单引号分隔。可以使用 Python 样式转义（"\"）转义引号字符。字符串值本身可以包含包含在反引号（"`"）中的变量表达式，当在变量表达式中使用时将对其进行评估。

示例：

.. code-block:: 

    string exampleStr = "I am a string"
    string exampleStrEscaped = "A \"quote escaped\" string"
    string exampleStrEscaped2 = """Another "escaped" string"""
    string exampleStrBoolExpression = "`True`"
    string exampleStrIfExpression = '`if(${USE_RED}, "red", "blue")`'
    string exampleStrExpanded = "`charA_${MODEL_CATEGORY}_${MODEL_VERSION}`"

:usda:`bool`
============

布尔值。接受的值为 :usda:`True`、:usda:`true`、:usda:`False` 或 :usda:`false`。

示例：

.. code-block:: usda

    bool exampleBool = False 
    bool exampleBool2 = true

:usda:`int64`
=============

64 位整数。

示例：

.. code-block:: usda

    int64 exampleInt = 43 
    int64 exampleIntNeg = -500

:usda:`<type>[]`
================

前面提到的类型之一的列表。列表只能包含一种类型的值。混合类型的列表将导致错误。

示例：

.. code-block:: usda

    string[] exampleStringList = ["red", "green", "blue"]
    int64[] exampleIntList = [4, 5, 6]
    bool[] exampleBoolList = [True, False, False, True]

.. _expression_variable_none_value:

:usda:`None`
============

:usda:`None` 是一个特殊情况值。目前，您不能将变量直接设置为 :usda:`None`。:usda:`None` 值只能在表达式中使用，并且对表达式函数很有用，如 :usda:`if()` 函数，在 :ref:`表达式函数参考 <expression_function_reference>` 中详细说明。

:usda:`None` 也不允许在表达式中的列表中。以下示例在评估时将导致错误：

.. code-block::

    `[1,2,3,None]` # 不允许包含 None 值的列表
    `[if(False, 1)]` # if() 函数将评估为 None，因此这在列表中也不允许

表达式变量和组合
====================================

与所有其他舞台元数据一样，表达式变量不在层堆栈中的子层之间组合，除了舞台的会话层和根层。这避免了可能导致不一致行为的循环或顺序依赖评估。

表达式变量*将*跨引用和有效负载组合。如果引用的层堆栈包含引用表达式变量的表达式，则引用层堆栈链中的表达式变量将组合在一起并用于评估这些表达式。但是，请注意，上面的子层限制仍然适用，因此只考虑在层堆栈根层上创作的表达式变量。

跨引用和有效负载组合确保内部使用引用变量的表达式的资产可以被另一个资产引用并且仍然按预期工作。这也使引用资产能够覆盖被引用资产使用的表达式变量。例如，如果您在 :filename:`model.usda` 中定义了以下内容：

.. code-block:: usda

    #usda 1.0
    (
        expressionVariables = {
            string MODEL_VARIANT = "blue"
        }
        defaultPrim = "Model_1"
    )
     
    def Xform "Model_1" (
        variants = {
            string modelVariant = "`${MODEL_VARIANT}`"
        }
        prepend variantSets = "modelVariant"
    )
    {
        ...modelVariant 定义省略...
    }

然后在您的舞台中引用 :usda:`model.usda</Model_1>`：

.. code-block:: usda

    #usda 1.0
    (
        expressionVariables = {
            string MODEL_VARIANT = "red"
        }
        defaultPrim = "Model_1"
    )
     
    over Xform "Model_1" (
        # 引用模型层，但应用舞台级别
        # MODEL_VARIANT 变量值
        references = @model.usda@</Model_1> 
    )
    {
    }

舞台根层 MODEL_VARIANT 变量将应用于引用对象，并将使用"red"变体。如果您在舞台中省略 MODEL_VARIANT，则将应用 :filename:`model.usda` 根层的 MODEL_VARIANT，并将使用"blue"变体。

******************************
创作变量表达式
******************************

表达式在 USD 场景数据中表示为用反引号（"`"）包围的字符串。表达式中使用的变量必须使用 ${variableName} 格式包含。

表达式可以使用表达式变量在评估时生成动态值。以下示例在表达式中使用两个变量来生成引用路径。

.. code-block:: usda

    references = @`${ASSET_DIRECTORY}/${CHARACTERS_DIRECTORY}/CharSetA.usda`@

混合表达式变量和字符串内容时，您可能需要转义特殊字符。以下示例显示转义字符的不同方式。

.. code-block:: 

    # 由于转义的反斜杠，以下表达式评估为"C:\USD\test.usd"或"D:\USD\test.usd"
    # （取决于 COND 评估为 true 还是 false）
    `if(${COND}, "C:\\USD\\test.usd", "D:\\USD\\test.usd")`  

    # 以下评估为"escaped_var_${X}"。由于转义的"$"，不发生替换。
    `"escaped_var_\${X}"` 

表达式还可以使用表达式函数添加条件逻辑。以下示例使用 :usda:`if()` 函数根据 USE_LOW_POLY_ASSETS 评估为 :usda:`true` 还是 :usda:`false` 有条件地在两个不同的引用路径之间选择。

.. code-block:: usda

    references = @`if(${USE_LOW_POLY_ASSETS}, "assetsLow/extraAsset.usda", "assetsNormal/extraAsset.usda")`@

表达式函数的完整列表在 :ref:`表达式函数参考 <expression_function_reference>` 中描述。

.. _expression_function_reference:

*****************************
表达式函数参考
*****************************

以下函数受表达式支持。对于所有函数，函数参数可以是值（:ref:`在层中定义表达式变量 <defining_expression_variables>` 中列出的类型）、变量或函数。

:usda:`defined(<variable name>, ...)`
=====================================

如果 <variable name> 在创作表达式的层可见的组合表达式变量集中定义，则返回 :usda:`true`，否则返回 :usda:`false`。此函数可以采用多个变量名。必须定义所有列出的变量名，此函数才能返回 true。请注意，变量名必须作为简单字符串提供——您不能在此函数中使用包含变量表达式的字符串。

示例：

.. code-block::

    defined("VARIABLE1", "VARIABLE2") # 如果 VARIABLE1 和 VARIABLE2 都定义，则返回 true
    if( defined("VARIABLE1"), ${VARIABLE1}, None) # 如果 VARIABLE1 定义，则返回 VARIABLE1 评估的任何值，否则 None

:usda:`if(<condition>, <true-value>, <false-value>)`
====================================================

如果 <condition> 评估为 true，则返回 <true-value>，否则返回 <false-value>。
