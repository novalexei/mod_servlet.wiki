#####\<filter\>

This is a container tag used to specify a filter and it's parameters.

A filter is run before servlets get called, so it's possible to "chain" 1 or more filters before the final servlet is hit.

There are two required elements:

- \<[filter-name](filter-name-ref)\> - the filter name, this is used to match the \<[filter-name](filter-name-ref)\> element in one or more \<[filter-mapping](filter-mapping-ref)\> tags
- \<[filter-factory](filter-factory-ref)\> - the location of the filter factory method.

There is also one optional element:

- \<[init-param](init-param-ref)\> - Define initial parameters for the servlet.

[To _web.xml_ reference page.](web.xml-reference)