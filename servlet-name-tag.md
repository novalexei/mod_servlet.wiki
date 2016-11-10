#####\<servlet-name\>

This tag specifies the servlet name.

The name is symbolic only, and does not have to match the name of the servlet class.

The purpose of this tag is to provide a way to match a \<[servlet](servlet-ref)\> tag which defines the servlet, with one or more \<[servlet-mapping](servlet-mapping-ref)\> tags, which define which URLs will activate the servlet. It is therefore a required sub-element of both of these elements. 

See Also:

- \<[filter-name](filter-name-ref)\> the equivalent tag for defining filters

[To _web.xml_ reference page.](web.xml-reference)