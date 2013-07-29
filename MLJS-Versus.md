This page compares MLJS against other alternatives. If you think of one I've missed, please let me know by logging an issue on GitHub.

==MLJS vs. Visualisation Widgets
MarkLogic includes some built in Visualisation Widgets. These are used extensively by the Application Builder web GUI wizard to create quick start applications. They too wrap the REST API and provide common search and graphing capabilities.

The Vis Widgets are quick to build and app and don't require developer level knowledge. The Application Builder wizard is a great place to start exploring content. Once you go beyond what is provided, however, then customising applications can be tricky.

Examples include customising how things are displayed - this requires XSLT, and means you lose control over rendering in application code as it's handed off to the server.

| Feature | MLJS | Visualisation Widgets |
|---|---|---|
| Core API | ... | ... |
| - Works in WebApp in a MarkLogic REST App | Yes | Yes |
| - Works in WebApp outside of MarkLogic | No, yet | Yes, via Proxy |
| - Works in NodeJS | Yes | No |
| - Wraps REST communication complexity (E.g. authentication) | Yes | ? |
| Widgets | ... | ... |
| - Search Bar, Paging, Sorting, Facets, Results widgets | Yes | Yes |
| - Search Context object to link widgets to one search | Yes | Yes |
| - Chart support for aggregations | No, yet | Yes |
| - Chart support for in document values | Yes | No |
| - Charts supported | All HighCharts, multi axes, multi series | Pie, Line, Column, scatter only, single series, single axis |
| - Co-occurence widget | Yes | No |
| - File Upload Widget | Yes, with Security | No |
| - XHTML security markings widget| Yes, with Doc properties and triple extraction | No |
| - Tabular Widget | Yes, Google Kratu | No |
| - Mapping widget | No, yet | Yes, with heatmaps and polygon creation |
| - Generic Document View page | No | Yes, via XSLT |
| Architecture | ... | ... |
| - Technologies required to customise | HTML, JavaScript only | HTML, JavaScript, XQuery/XSLT |
| - ML 7 Semantic widgets | Yes - SPARQL query builder, entity list, entity facts | No |
| - Dependencies | HighCharts for charting, none otherwise | HighCharts and jQuery |
| - Layout support | External, use HTML and CSS | Internal, use HTML, CSS, XSLT |
