.. 不幸的是，我们对所有资源页面禁用了 "titlesonly" 的子结构，但直到我们能够找出如何有选择地为术语表执行此操作之前，我们只能这样。术语表太长，不适合以这种方式索引

.. 请注意，对于 RTD 主题的左侧导航，此文件中的某些设置会被 conf.py 中的 RTD 设置替换。例如：maxdepth 被 conf.py 中的 navigation_depth 替换

.. toctree::
   :hidden:
   :titlesonly:
   :caption: 学习

   intro
   intro_to_openexec
   术语和概念 <glossary>
   教程 <tut_usd_tutorials>
   dl_downloads
   usd_products

.. toctree::
   :hidden:
   :caption: 用户指南
   :maxdepth: 1

   集合和模式 <user_guides/collections_and_patterns>
   颜色 <user_guides/color_user_guide>
   命名空间编辑 <user_guides/namespace_editing>
   USD 渲染 <user_guides/render_user_guide>
   Primvars <user_guides/primvars>
   模式域 <user_guides/schemas/index>
   时间和动画值 <user_guides/time_and_animated_values.rst>
   变量表达式 <user_guides/variable_expressions>

.. toctree::
   :hidden:
   :caption: 参考
   :maxdepth: 1

   apiDocs
   工具集 <toolset>
   技术规范 <spec>
   提案 <wp>
   常见问题 <usdfaq>
   性能考虑 <maxperf>
   性能指标 <ref_performance_metrics>
   第三方插件 <plugins>

.. toctree::
   :hidden:
   :caption: 协作

   GitHub 源代码 <https://github.com/PixarAnimationStudios/OpenUSD>
   OpenUSD 论坛 <https://forum.openusd.org>
   贡献指南 <contributing_to_usd>
   贡献者 <contributors>
   发布计划 <release_schedule>

.. toctree::
   :hidden:
   :titlesonly:
   :caption: 新闻

   press_opensource_release
   press_opensource_announce

