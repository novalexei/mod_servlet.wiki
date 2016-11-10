#####\<filter-name\>

This tag specifies the filter name.

The name is symbolic only, and does not have to match the name of the java class.

The purpose of this tag is to provide a way to match a \<[filter](filter-ref)\> tag which defines the filter, with one or more \<[filter-mapping](filter-mapping-ref)\> tags, which define which URLs will activate the filter. It is therefore a required sub-element of both of these elements.

See Also:

- \<[servlet-name](servlet-name-ref)\> the equivalent tag for defining servlets

[To _web.xml_ reference page](web.xml-reference)