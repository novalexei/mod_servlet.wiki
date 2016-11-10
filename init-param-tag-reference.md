#####\<init-param\>

This tag provides parameters to a single servlet or filter.

To access the values from your code, use the following syntax:

```cpp
optional_ref<const std::string> value = get_servlet_config().get_init_parameter("parameterName");
```

A single \<init-param\> tag is used for each parameter.

The actual parameter name and value are set using \<[param-name](param-name-tag-reference)\> and \<[param-value](param-value-tag-reference)\>.

Example usage in _web.xml_, for providing parameters to a servlet:

```xml
<servlet>
    <servlet-name>My Servlet</servlet-name>
    <servlet-factory>libmy.so:myServlet</servlet-factory>
    <init-param> 
        <param-name>debugUsers</param-name> 
        <param-value>true</param-value> 
    </init-param> 
</servlet>
```

See Also:

- \<[param-name](param-name-tag-reference)\> - define parameter name
- \<[param-value](param-value-tag-reference)\> - set parameter value 


[To _web.xml_ reference page](web.xml-reference)