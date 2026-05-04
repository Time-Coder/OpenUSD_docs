.. include:: ../rolesAndUtils.rst

.. _collections_and_patterns:

########################
集合和模式
########################

使用集合来描述场景中的一组异构对象。集合可以直接标识属于图元的图元和属性，还可以标识其他集合，这些集合的整个内容也将包含在集合中。

集合用于促进需要在场景中灵活表示对象集的工作流程。OpenUSD 中集合的示例用例包括灯光链接功能，您指定给定灯光照明的对象集合，以及将材质绑定到集合，您可以将材质绑定到模型的复杂逻辑"部分"集合。您甚至可以通过在其他集合中包含集合来在工作流程中聚合集合。

集合的成员资格通过两种方式之一指定。第一种方式使用基于目标的规则来指定哪些对象包含（和排除）在集合中。以这种方式配置的集合被认为处于**关系模式**。第二种指定成员资格的方式使用基于表达式的语法来匹配要包含在集合中的对象。以这种方式配置的集合是**基于模式的集合**，集合被认为处于**表达式模式**。请注意，您不能混合集合配置。集合可以配置为在关系模式或表达式模式下工作，但不能两者混合。您可以通过 ``mode`` 属性指定集合应使用的模式。

集合在应用了 CollectionAPI 模式的图元中定义。CollectionAPI 模式是多次应用模式，因此可以使用不同的实例名称多次应用于图元，以在单个图元上定义多个集合。

以下示例显示了一个具有两个集合的单个图元。``relCollection`` 集合是一个关系模式集合，包含 :sdfpath:`/World/Clothing/Shirts` 和 :sdfpath:`/World/Clothing/Pants` 路径上的所有对象。``expCollection`` 集合是一个基于模式的集合，匹配 :sdfpath:`/World/Clothing/Shirts` 路径上以"Red"开头的所有对象及其后代。

.. code-block:: usda

    def "CollectionPrim" (
        prepend apiSchemas = ["CollectionAPI:relCollection", "CollectionAPI:expCollection"]
    )
    {
        # 使用"includes"指定集合成员资格
        rel collection:relCollection:includes = [
            </World/Clothing/Shirts>,
            </World/Clothing/Pants>,
        ]
        uniform token collection:relCollection:mode = "relationship"

        # 使用路径表达式指定集合成员资格
        pathExpression collection:expCollection:membershipExpression = "/World/Clothing/Shirts/Red*//"
        uniform token collection:expCollection:mode = "expression"
    }

.. contents:: 目录
    :local:
    :depth: 3

.. _basic_usage:

***********
基本用法
***********

要创建和配置集合，请使用以下步骤：

1. 将 CollectionAPI 模式应用于将包含集合的图元，可以在 USD 数据中以编程方式完成。

   .. code-block:: usda

       def "CollectionPrim" (
           prepend apiSchemas = ["CollectionAPI:myCollection"]
       )
       {
           ...
       }

   .. code-block:: python

       collectionPrim = stage.DefinePrim("/CollectionPrim")
       myCollection = Usd.CollectionAPI.Apply(collectionPrim, "myCollection")

2. 通过设置关系模式集合或基于模式集合的属性来配置集合中的对象，如下面的 :ref:`relationship_mode_collections` 和 :ref:`pattern_based_collections` 中所述。使用 ``mode`` 属性配置集合将使用的成员资格模式。

要从配置的集合中查询集合中的对象或路径，请使用以下步骤：

1. 通过调用其 ``ComputeMembershipQuery()`` 方法，根据集合配置计算完全解析的对象集。这将返回用于查询集合的 ``CollectionMembershipQuery`` 对象。请注意，每当集合配置更改时，您需要调用 ``ComputeMembershipQuery()``。

   .. code-block:: python

       query = myCollection.ComputeMembershipQuery()

2. 使用查询对象以及 ``ComputeIncludedObjects()`` 或 ``ComputeIncludedPaths()`` API 来获取集合的匹配对象或路径集（分别），针对特定舞台进行查询。

   .. code-block:: python

       matchedObjects = Usd.CollectionAPI.ComputeIncludedObjects(query, stage)
       for obj in matchedObjects:
           # ... 对每个匹配对象执行操作 ...

       matchedPaths = Usd.CollectionAPI.ComputeIncludedPaths(query, stage)
       for path in matchedPaths:
           # ... 对每个匹配路径执行操作 ...

   请注意，``ComputeIncludedObjects()`` 和 ``ComputeIncludedPaths()`` 采用可选的 ``PrimFlagsPredicate`` 参数，默认为 ``Usd.PrimDefaultPredicate``。如果您需要匹配抽象（类）图元，您需要使用包含抽象图元的遍历谓词，例如 ``PrimAllPrimsPredicate``。

   .. code-block:: python

       # 获取所有图元，包括抽象图元
       matchedObjects = Usd.CollectionAPI.ComputeIncludedObjects(query, stage, Usd.PrimAllPrimsPredicate)

3. 如果您已经在场景中遍历对象，并希望将检查对象是否在集合中作为遍历的一部分，查询对象提供 ``IsPathIncluded()`` 方法来直接检查路径是否在集合中。

   .. code-block:: python

       # 检查 /MyPath/PrimA 是否在 myCollection 中
       if query.IsPathIncluded("/MyPath/PrimA"):
           # ...PrimA 在集合中，相应处理...


.. _collections_mode:

配置成员资格模式
===========================

在大多数情况下，您将配置集合以使用特定的成员资格模式（"关系"或"表达式"），并设置适当的关系模式或表达式模式属性。以下简单示例使用 ``mode`` 指定"myCollection"使用关系模式。

.. code-block:: usda

    def "CollectionPrim" (
        prepend apiSchemas = ["CollectionAPI:myCollection"]
    )
    {
        # 指定 myCollection 使用关系模式
        uniform token collection:myCollection:mode = "relationship"

        # ...
        # 指定关系模式属性，如 includes/excludes 等
        # ...
    }

您可以在同一集合实例中创作关系模式属性和基于模式的属性，但是集合将仅使用为其配置的工作模式适当的属性。在前面的示例中，基于模式的 ``membershipExpression`` 属性的任何创作值都将被忽略。

如果未创作 ``mode``，则使用回退的"自动"模式，集合的成员资格模式确定如下。如果集合的 ``includes`` 和/或 ``excludes`` 设置为有效目标，或其 ``includeRoot`` 属性设置为 ``true``，则集合处于关系模式，任何创作的基于模式的属性都将被忽略。否则，集合处于表达式模式，并使用创作的 ``membershipExpression``。在以下示例中，未在"myCollection"上创作 ``mode``，但由于设置了 ``includes``，集合将被视为关系模式集合（并且 ``membershipExpression`` 值将被忽略）。

.. code-block:: usda

    def "CollectionPrim"
    (
        prepend apiSchemas = ["CollectionAPI:myCollection"]
    )    
    {
            # 关系模式集合属性
            rel collection:myCollection:includes = [
                </World/Plants/Flowers>,
                </Outside/Creatures>,
            ]

            # 基于模式的集合属性
            pathExpression collection:myCollection:membershipExpression = "/World/Plants//S*"

            # 未设置成员资格模式，将回退到自动
    }

要查询集合使用的成员资格模式，请使用 ``IsInRelationshipsMode()`` 和 ``IsInExpressionMode()`` API。

.. code-block:: python

    colPrim = stage.GetPrimAtPath("/CollectionPrim")
    collection = Usd.CollectionAPI(colPrim, "myCollection")

    if collection.IsInRelationshipsMode():
        # 检查 includes
        includesRel = collection.GetIncludesRel()
        # ...
    if collection.IsInExpressionMode():
        # 检查基于模式的表达式
        expressionAttr = collection.GetMembershipExpressionAttr()
        # ...

.. _relationship_mode_collections:

*****************************
关系模式集合
*****************************

关系模式集合使用"包含/排除"规则来定义集合中的成员资格。这些规则通过集合图元上的 ``includes`` 和 ``excludes`` 关系以及 ``includeRoot`` 属性定义。此外，``expansionRule`` 属性控制如何扩展 ``includes`` 和 ``excludes`` 规则。

.. _configuring_relationship_mode_collections:

配置关系模式集合
=========================================

使用 CollectionAPI 模式中的以下内置属性来配置关系模式中集合的成员资格，其中 ``instanceName`` 是用户提供的已应用 API 模式实例名称：

* ``rel collection:instanceName:includes``：指定包含在集合中的目标列表。这可以直接 targeting 图元或属性。集合可以通过使其 includes 关系 targeting 要包含的集合的 ``collection:otherInstanceName`` 属性来插入另一个集合的规则。请注意，包含另一个集合并不保证该集合的内容将在最终集合中；相反，规则被合并。这意味着，例如，排除条目可能排除包含集合的一部分。当集合包含一个或多个集合时，如果存在对同一路径的冲突意见，则将目标添加到 ``includes`` 关系的顺序可能变得重要。对于同一路径，稍后添加的目标被认为比早期目标更强。

* ``rel collection:instanceName:excludes``：指定在此集合中包含的路径下方排除的目标列表。这可以直接 targeting 图元或属性，但不能 targeting 另一个集合。这是为了保持成员资格确定逻辑简单、高效且易于推理。集合排除不在其中的路径是无效的。此类"孤立"排除路径的存在不会影响集合中包含的路径集，但可能会影响查询集合中路径的成员资格或枚举属于集合的对象的性能。

  在某些情况下，表达包含除某些路径之外的所有内容的集合很有用。为了支持这一点，具有不是任何包含的后代的排除的关系模式集合将包含伪根路径 :sdfpath:`/`。

* ``bool collection:instanceName:includeRoot``：指示是否应将伪根路径 :sdfpath:`/` 计为包含目标路径之一。需要此单独属性，因为关系不能直接 targeting 根。回退值为 ``false``。

* ``uniform token collection:instanceName:mode``：指示集合的成员资格模式。对于关系模式集合，这应设置为 ``relationship``。

以下属性为集合提供额外的配置方面：

* ``uniform token collection:instanceName:expansionRule``：指定如何扩展 includes 和 excludes 关系目标以确定集合的成员。可能的值包括：

  * ``expandPrims``：所有 ``includes`` 关系目标的后代图元（而不是 ``excludes`` 关系目标的后代）属于集合。任何 includes-targeted 属性路径也属于集合。这是默认行为。
  * ``expandPrimsAndProperties``：类似于 ``expandPrims``，但所有包含图元上的所有属性也属于集合。
  * ``explicitOnly``：只有 ``includes`` 关系目标中的路径而不是 ``excludes`` 关系目标中的路径属于集合。

以下示例显示了一个关系模式集合，配置为包含 :sdfpath:`/World/Lights` 上的所有图元（但不是属性）和来自 :sdfpath:`/ExtraLights.collection:allExtraLights` 上单独集合的图元，但排除 :sdfpath:`/World/Lights/TestLights` 上的图元。

.. code-block:: usda

    def "CollectionPrim" (
        prepend apiSchemas = ["CollectionAPI:allProdLights"]
    )
    {
        # 设置集合扩展规则以指定如何扩展集合的路径
        uniform token collection:allProdLights:expansionRule = "expandPrims"

        # 设置 includes/excludes 以包含除 /World/Lights/TestLights 下的所有灯光
        rel collection:allProdLights:includes = [
            </World/Lights>,
            </ExtraLights.collection:allExtraLights>
        ]
        rel collection:allProdLights:excludes = [
            </World/Lights/TestLights>,
        ]

        # 指定 allProdLights 的成员资格模式为关系模式
        uniform token collection:allProdLights:mode = "relationship"
    }

.. _pattern_based_collections:

*************************
基于模式的集合
*************************

基于模式的集合提供了定义 USD 集合中对象集的替代方法。您不是指定要在集合中包含和排除的路径规则，而是提供**路径表达式**，集合 API 使用该表达式来匹配舞台中的对象。

基于模式的集合在场景层次结构和组成复杂的情况下很有帮助，并且不可能设置代表您想要的集合的包含和排除规则。基于模式的集合使用可以匹配路径名称、对象特征和其他不严格依赖于场景层次结构的机制的表达式。您还可以创建引用其他表达式的表达式，以获得更大的灵活性。

基于模式的集合的一个示例用例是灯光链接。渲染 USD 场景时，您可能需要控制哪些几何体由特定灯光照明。为了支持这一点，USD 提供灯光链接，使用 ``collection:lightLink`` 对象集合（LightAPI 模式的一部分）来指定哪些对象由灯光照明。但是，场景中的灯光可能广泛分布在具有不同层次结构的许多层中。可能很难想出一组适当捕获您要添加到集合中的所有灯光的包含/排除规则，并且这些规则可能不适用于场景中灯光的未来更改。使用基于模式的集合，您可以使用名称和路径通配符、表达式逻辑和其他限定符（如要求图元应用 LightAPI 模式）来组装您的集合。

基于模式的集合在应用了 CollectionAPI 模式、``membershipExpression`` 属性设置为有效路径表达式且 ``mode`` 属性设置为 ``expression`` 的图元中定义。

.. _path_expressions:

路径表达式
================

路径表达式包含零个或多个模式、运算符和对其他表达式的引用，用于捕获您要匹配的对象集。您通常会将路径表达式创作成字符串，并使用这些字符串在应用了 CollectionAPI 模式的图元上设置 pathExpression 属性（有关更多详细信息，请参阅下面的 :ref:`configuring_pattern_based_collections`）。

.. _path_patterns:

路径模式
-------------

模式是遵循 ``Sdf.Path`` 语法规则的字符序列，结合可选的 glob 样式通配符字符和可选的谓词函数。模式中的路径可以是绝对的或相对的。

.. _glob_style_wildcards:

Glob 样式通配符
^^^^^^^^^^^^^^^^^^^^

支持的 glob 样式通配符字符是：

* ``*``：匹配零个或多个字符，但不匹配路径或属性分隔符。示例：``/char*`` 可以匹配 :sdfpath:`/char`、:sdfpath:`/character`，但不匹配 :sdfpath:`/char/arm` 或 :sdfpath:`/char.myAttribute`。
* ``?``：匹配任何单个字符，但不匹配路径或属性分隔符。示例：``/appl?`` 可以匹配 :sdfpath:`/apple` 或 :sdfpath:`/apply`，但不匹配 :sdfpath:`/applesauce` 或 :sdfpath:`/appl.price`。
* ``//``：匹配任何路径层次结构，用于匹配任意长度路径序列。示例：``/primA//leafB`` 可以匹配 :sdfpath:`/primA/leafB` 或 :sdfpath:`/primA/child1/child2/leafB`。

.. _predicate_functions:

谓词函数
^^^^^^^^^^^^^^^^^^^

您可以选择在模式中包含谓词函数。谓词函数允许您为匹配图元和属性添加额外的限定符。例如，您可以指定任何匹配特定基础模式（例如 ``/foo*``）的对象也需要应用特定的 API 模式才能匹配，通过添加 ``hasAPI`` 谓词函数：

.. code-block:: 

    /foo*{hasAPI:MaterialBindingAPI}

谓词函数可以接受参数，包括命名参数，并且可能具有参数的默认值。OpenUSD 提供几个内置谓词函数（如下所列）。

要将谓词函数与模式一起使用，请使用 ``{predicate-name}`` 格式指定谓词函数。以下示例匹配以"char"开头且是抽象（类）的根级别图元：

.. code-block::

    /char*{abstract}

如果谓词函数接受参数，您可以使用 ``{predicate-name:arg1, arg2, etc}`` 格式或 ``{predicate-name(arg1, arg2, etc)}`` 格式按顺序列出它们。以下示例匹配以"char"开头且是类或 over 的根级别图元：

.. code-block::

    /char*{specifier:class,over}
    /char*{specifier(class,over)}

如果谓词函数接受命名参数，您可以按名称指定它们，使用 ``{predicate-name(arg1name=arg1value, arg3name = arg3value, arg2name=arg2value, etc)}`` 格式。以下示例匹配以"char"开头的根级别图元，这些图元对变体集 ``myVariantSet`` 具有 ``blue`` 的变体选择，对变体集 ``myVariantSet2`` 具有 ``red`` 的变体选择。

.. code-block::

    /char*{variant(myVariantSet=blue, myVariantSet2=red)}

如果谓词函数前面没有模式，则隐含 ``*`` 是期望的模式。同样，如果表达式仅由谓词函数组成，则假定 ``//*`` 是预期的模式。

.. code-block::

    /primA/{abstract} # 等价于"/primA/*{abstract}"，primA 下所有抽象的对象
    {abstract}        # 等价于"//*{abstract}"，场景中所有抽象的对象

谓词函数可以使用 ``not``、``and``、``or`` 布尔运算符组合，并使用 ``( )`` 分组。以下匹配以 ``standin`` 开头、应用了 MaterialBindingAPI 模式且不是 Sphere 或 Cube 的图元。

.. code-block::

    /standin*{hasAPI:MaterialBindingAPI and not (isa:Sphere or isa:Cube)}

CollectionAPI 提供以下内置谓词函数：

* ``abstract(bool=true)`` 匹配是或不是抽象的图元。
* ``defined(bool=true)`` 匹配是或不是定义的图元。
* ``model(bool=true)`` 匹配是或不是被认为是模型的图元。
* ``group(bool=true)`` 匹配是或不是被认为是组的图元。
* ``kind(kind1, ... kindN, strict=false)`` 匹配任何给定种类的图元。如果 ``strict=true``，不允许匹配子种类，只允许精确匹配。
* ``specifier(specifier1, ... specifierN)`` 匹配具有任何给定说明符的图元。
* ``isa(typeName1, ... typeNameN, strict=false)`` 匹配是任何类型化模式 typeName1..N 或子类型的图元。如果 ``strict=true``，不允许子类型。
* ``hasAPI(typeName1, ... typeNameN, instanceName='')`` 匹配具有任何已应用 API 模式 1..N 的图元。如果提供了 ``instanceName``，图元必须具有具有该 instanceName 的已应用 API 模式。
* ``variant(setName1 = selGlob1, ... , setNameN = selGlobN)`` 匹配对变体集 setName1..N 具有与 selGlob1..selGlobN 中的字面名称或 glob 模式匹配的变体选择的图元。

.. _logical_operators:

逻辑运算符
^^^^^^^^^^^^^^^^^

使用运算符将代数逻辑应用于模式和表达式引用，以完善您的表达式。大多数运算符用于模式或表达式引用之间（例如"leftPattern <operator> rightPattern"）。

支持的运算符是：

* ``+``：并集。匹配左或右模式操作数匹配的所有对象，或两个模式匹配的对象。示例：``/foo* + /*bar`` 可以匹配 :sdfpath:`/foofoo`、:sdfpath:`/barbar` 和 :sdfpath:`/foobar`。
* ``(空格)``：隐式并集。模式之间的空格被视为隐式并集，其行为与并集完全相同。``/foo* /*bar`` 与 ``/foo* + /*bar`` 相同。
* ``&``：交集。仅匹配左和右模式操作数都匹配的对象。例如 ``/foo* & /*bar`` 可以匹配 :sdfpath:`/foobar`，但不匹配 :sdfpath:`/foofoo` 或 :sdfpath:`/barbar`。
* ``-``：差集。匹配左模式操作数匹配的对象，但丢弃任何也会被右模式操作数匹配的匹配项。例如，``/foo* - /*bar`` 可以匹配 :sdfpath:`/foo` 和 :sdfpath:`/foofoo`，但不匹配 :sdfpath:`/foobar` 或 :sdfpath:`/barbar`。
* ``~``：补集。匹配模式操作数未匹配的所有内容。例如，``~/foo*`` 匹配除 :sdfpath:`/foo`、:sdfpath:`/foofoo` 等路径之外的所有内容。
* ``( )``：分组。使用括号将模式加运算符分组为逻辑组以强制执行评估顺序。

.. _expression_references:

表达式引用
^^^^^^^^^^^^^^^^^^^^^

表达式可以引用其他表达式，这对于从"基础"表达式集构建复杂表达式或在场景或代码中重用表达式很有用。

表达式引用以 ``%`` 开头，后跟图元路径、``:`` 和名称。子表达式的名称可以在 USD 数据或代码中定义。请注意，表达式引用的名称中不允许使用通配符。

例如，您可能有一个"allFruit"表达式，由 ``/Fruit/apple /Fruit/banana /Fruit/*berry`` 组成，以及一个引用 allFruit 的"allFood"表达式：``%/myPrim:allFruit + /Cheese* + /Meat*``。当解析"allFood"表达式时，解析的 allFruit 表达式将包含在引用 allFruit 表达式的位置。

如果您需要从同一图元上的兄弟集合引用表达式，则可以省略图元路径。使用前面的示例，如果 allFruit 和 allFood 恰好是同一图元中两个不同集合的表达式属性，则 allFood 表达式可以将 allFruit 引用为：``%:allFruit + /Cheese* + /Meat*``

.. note::
    请注意，您不能在基于模式的集合中将关系模式集合（使用 includes/excludes 规则）引用为子表达式。您只能引用其他基于模式的集合表达式作为子表达式。有关计算您可以引用的关系模式集合的等效表达式的详细信息，请参阅 :ref:`expression_for_relationship_mode_collection`。

.. _resolving_expressions:

解析使用表达式引用的表达式
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在基于模式的集合中解析命名表达式引用时，表达式名称是包含集合的 ``membershipExpression`` 的属性名称。使用前面的 allFruit 和 allFood 示例，在您的 USD 数据中，您可能有一个应用了 CollectionAPI 模式的图元，看起来像：

.. code-block:: usda

    def "Food" 
    (
        prepend apiSchemas = ["CollectionAPI:allFruit", "CollectionAPI:allFood"]
    )
    {
        pathExpression collection:allFruit:membershipExpression = "/Fruit/apple /Fruit/banana /Fruit/*berry"
        uniform token collection:allFruit:mode = "expression"

        pathExpression collection:allFood:membershipExpression = "%:allFruit + /Cheese* + /Meat*"
        uniform token collection:allFood:mode = "expression"
        ...
    }

USD 将在解析完整表达式时查找具有引用名称的 pathExpression 属性。当查询集合时，表达式将使用组成的舞台自动解析。您还可以通过调用 ``ResolveCompleteMembershipExpression()`` 获取完全解析的表达式。使用前面的示例，以下 Python 示例从 allFood 集合获取完全解析的表达式。

.. code-block:: python

    collectionPrim = stage.GetPrimAtPath("/Food")
    allFoodCollection = Usd.CollectionAPI(collectionPrim, "allFood")
    resolvedExp = allFoodCollection.ResolveCompleteMembershipExpression()

任何无法解析的表达式引用都将替换为空/无表达式。

.. note::
    通常您不需要自己解析成员资格表达式，因为用于 :ref:`查询哪些对象属于集合 <basic_usage>` 的 ``CollectionMembershipQuery`` 将为您完成。但是，如果您直接使用路径表达式，您可以使用 ``Sdf.PathExpression`` API，如 :usdcpp:`Sdf.PathExpression.ResolveReferences()<SdfPathExpression::ResolveReferences>` 和 :usdcpp:`Sdf.PathExpression.ComposeOver()<SdfPathExpression::ComposeOver>` 来进行自己的自定义表达式引用解析。

.. _weaker_expression_references:

处理较弱的表达式引用
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

还有一个额外的便利"较弱"表达式引用，使用 ``%_`` 语法来引用较弱的表达式。较弱表达式是来自进行引用的表达式属性的较弱组合弧的表达式属性意见。例如，您可能在层中定义了以下集合图元"Animals"：

.. code-block:: usda

    def "World" ()
    {
        def "Animals" (
            prepend apiSchemas = ["CollectionAPI:expTest"]
        )
        {
            pathExpression collection:expTest:membershipExpression = "/World/Animals/Fish/Halibut"
            uniform token collection:expTest:mode = "expression"


            def "Fish"
            {
                def "Tuna"
                {
                }
                def "Salmon"
                {
                }
                def "Halibut"
                {                
                }
            }
        }
    }

在另一层中，您引用 :sdfpath:`/World/Animals` 图元，但覆盖 expTest 路径表达式属性：

.. code-block:: usda

    def "World" ()
    {
        def "Animals" (
            prepend apiSchemas = ["CollectionAPI:expTest"]
            references = @weakerSubRef.usda@</World/Animals>
        )
        {
            pathExpression collection:expTest:membershipExpression = "/World/Animals/Fish/Goldfish"
            uniform token collection:expTest:mode = "expression"

            def "Fish"
            {
                def "Goldfish"
                {
                }
            }
        }
    }

查询 expTest 集合将仅匹配 :sdfpath:`/World/Animals/Fish/Goldfish`。如果您还想包含来自引用图元中 expTest 表达式的匹配项，您将使用 ``%_`` 语法：

.. code-block:: usda

    def "World" ()
    {
        def "Animals" (
            prepend apiSchemas = ["CollectionAPI:expTest"]
            references = @weakerSubRef.usda@</World/Animals>
        )
        {
            pathExpression collection:expTest:membershipExpression = "/World/Animals/Fish/Goldfish + %_"
            uniform token collection:expTest:mode = "expression"

            def "Fish"
            {
                def "Goldfish"
                {
                }
            }
        }
    }

expTest 集合现在将包含来自较弱 :sdfpath:`/World/Animals` 引用的匹配项，集合将匹配 :sdfpath:`/World/Animals/Fish/Goldfish` 和 :sdfpath:`/World/Animals/Fish/Halibut`。

如果 OpenUSD 无法从组成的场景中解析较弱表达式，则 ``%_`` 引用将替换为空/无表达式。

.. _additional_considerations:

额外表达式注意事项
-------------------------------------

OpenUSD 将在可能时自动简化表达式。前导和尾随空格被忽略，表达式逻辑被简化。例如，``// - /foo`` 的表达式会自动简化为 ``~/foo``。如果您需要知道简化的表达式，请使用 ``PathExpression.GetText()``：

.. code-block:: python

    testExpressionString = "// - /foo"  # 这应该简化为"~/foo"
    testExpression = Sdf.PathExpression(testExpressionString)
    print("Simplified expression text: " + testExpression.GetText()) # 应该返回"~/foo"

OpenUSD 提供几个便利表达式，如"Nothing"和"Everything"：

.. code-block:: python

    pathExp = Sdf.PathExpression()            # 空表达式，不匹配任何内容
    pathExp = Sdf.PathExpression.Nothing()    # 与空表达式相同，不匹配任何内容
    pathExp = Sdf.PathExpression.Everything() # 匹配所有内容，等价于"//"

.. _configuring_pattern_based_collections:

配置基于模式的集合
=====================================

使用 CollectionAPI 模式中的以下内置属性来配置基于模式的集合中的成员资格，其中 ``instanceName`` 是用户提供的已应用 API 模式实例名称：

* ``uniform pathExpression collection:instanceName:membershipExpression``：定义用于测试集合中对象成员资格的路径表达式。

* ``uniform token collection:instanceName:mode``：指示集合的成员资格模式。对于基于模式的集合，这应设置为 ``expression``。

以下属性为集合提供额外的配置方面：

* ``uniform token collection:instanceName:expansionRule``：指定如何针对 ``membershipExpression`` 测试匹配的场景对象以确定成员资格。可能的值包括：

  * ``expandPrims``：``ComputeIncludedObjects()`` 和 ``ComputeIncludedPaths()`` CollectionAPI API 仅针对 ``membershipExpression`` 测试图元以确定成员资格。这是默认行为。
  * ``expandPrimsAndProperties``：类似于 ``expandPrims``，但所有包含图元上的所有属性也属于集合。
  * ``explicitOnly``：等价于 ``expandPrims``。

以下示例显示了一个基于模式的集合，配置为匹配应用了 LightAPI 模式并匹配"/World/Light*"路径表达式的图元（但不是属性）。

.. code-block:: usda

    def "CollectionPrim" (
        prepend apiSchemas = ["CollectionAPI:myCollection"]
    )
    {
        # 设置集合扩展规则以指定如何扩展集合的路径
        uniform token collection:myCollection:expansionRule = "expandPrims"

        # 使用我们想要的路径表达式设置 myCollection:membershipExpression
        pathExpression collection:myCollection:membershipExpression = "/World/Light*{hasAPI:LightAPI}"

        # 指定 myCollection 的成员资格模式为表达式模式
        uniform token collection:myCollection:mode = "expression"
    }

您还可以使用 CollectionAPI 方法以编程方式设置属性：

.. code-block:: python

    collectionPrim = stage.DefinePrim("/CollectionPrim")
    myCollection = Usd.CollectionAPI.Apply(collectionPrim, "myCollection")
    # 设置表达式
    myCollection.CreateExpansionRuleAttr(Usd.Tokens.expandPrims)  
    pathExp = Sdf.PathExpression("/World/Light*{hasAPI:LightAPI}") 
    expressionAttr = myCollection.CreateMembershipExpressionAttr(pathExp)
    # 设置成员资格模式
    myCollection.CreateModeAttr(Usd.Tokens.expression)

.. _expression_for_relationship_mode_collection:

获取关系模式集合的表达式
=========================================================

如前所述，集合可以在关系模式下工作，使用包含/排除规则，或在表达式模式下工作，使用路径表达式。集合不能同时在两种模式下工作。此外，您不能在表达式模式集合的路径表达式中引用关系模式集合。但是，您可以让 OpenUSD 计算关系模式集合的等效表达式，然后在需要时引用该表达式。

要计算等效表达式，请使用 ``ComputePathExpressionFromCollectionMembershipQueryRuleMap()``。以下示例显示如何从关系模式集合获取等效表达式。

.. code-block:: python

    # 获取现有的关系模式集合
    collectionPrim = stage.GetPrimAtPath("/World/MyCollection")
    relationshipModeCollection = Usd.CollectionAPI(collectionPrim, "relationshipCollection")    

    # 首先计算关系模式集合的成员资格查询
    collectionQuery = relationshipModeCollection.ComputeMembershipQuery()

    # 获取等效表达式
    equivalentExpression = Usd.ComputePathExpressionFromCollectionMembershipQueryRuleMap(
                collectionQuery.GetAsPathExpansionRuleMap())

    # ...根据需要使用 equivalentExpression...

获得等效表达式后，您可以将该表达式创作到新集合或现有集合的 ``membershipExpression`` 上。您可以使用等效表达式通过将 ``membershipExpression`` 创作为等效表达式**并**将 ``mode`` 设置为"expression"，将关系模式集合转换为等效的表达式模式集合。
