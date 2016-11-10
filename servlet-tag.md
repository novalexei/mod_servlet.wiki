#####\<servlet\>

This is a container tag used to specify a __mod_servlet__ servlet and it's parameters.

There are two required elements:

- \<[servlet-name](servlet-name-ref)\> - the servlet name, this is used to match the \<[servlet-name](servlet-name-ref)\> element in one or more \<[servlet-mapping](servlet-mapping-ref)\> tags
- \<[servlet-factory](servlet-factory-ref)\> - the location of the servlet factory method.

There is also two optional elements:

- \<[init-param](init-param-ref)\> - Define initial parameters for the servlet.
- \<[load-on-startup](load-on-startup-ref)\> - Requests the container to load the servlet on startup rather than on the first access.

Full Servlet Definition Example:

```xml
<servlet>
    <servlet-name>Simple</servlet-name>
    <servlet-factory>libsimple.so:simpleServlet</servlet-factory>
</servlet>
<servlet-mapping>
    <servlet-name>Simple</servlet-name>
    <url-pattern>/servlet/SimpleServlet</url-pattern>
</servlet-mapping>
```
[To _web.xml_ reference page](web.xml-reference)