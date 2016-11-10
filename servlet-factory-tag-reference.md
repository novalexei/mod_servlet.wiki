#####\<servlet-factory\>

The location for the factory method which will create the servlet.

The format of factory string is following: `shared-library:method-name` or `shared-library(context):method-name`

Here:

- _shared-library_ - full name of shared library in `application-root/WEB-INF/lib` where factory method should be searched
- _method-name_ - name of the factory method which is defined in _shared-library_ and declared as `extern "C"`
- _context_ - context of the application where the _shared-library_ is located. This can be specified if there is a need to load servlet from different web application.

More on defining servlet factory methods are in [http_servlet reference](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__servlet.html)

See Also:

- \<[filter-factory](filter-factory-tag-reference)\> the equivalent tag for defining filters

[To _web.xml_ reference page](web.xml-reference)