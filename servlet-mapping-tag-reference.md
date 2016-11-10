#####\<servlet-mapping\>

This tag specifies a URL mapping for a servlet that has been defined with the \<[servlet](servlet-tag-reference)\> tag.

One or more servlet tags and servlet-mappings must exist for each servlet, to tell __mod_servlet__ when to call the servlet.

Multiple servlet-mapping tags can be specified for a single \<[servlet](servlet-tag-reference)\>, providing different URL patterns. See the \<[url-pattern](url-pattern-tag-reference)\> tag for examples.

A servlet-mapping must not be defined in web.xml before the servlet entry.

There are two required elements:

- \<[servlet-name](servlet-name-tag-reference)\> - the servlet name, as specified in the \<[servlet-name](servlet-name-tag-reference)\> element of the \<[servlet](servlet-tag-reference)\> tag
- \<[url-pattern](url-pattern-tag-reference)\> - the mapping, eg: *.do 

Example servlet and servlet-mapping configuration:

```xml
<servlet>
    <servlet-name>My Servlet</servlet-name>
    <servlet-factory>libmy.so:myServlet</servlet-factory>
</servlet>
<servlet-mapping>
    <servlet-name>My Servlet</servlet-name>
    <url-pattern>/some/path/*</url-pattern>
</servlet-mapping>
```

[To _web.xml_ reference page](web.xml-reference)