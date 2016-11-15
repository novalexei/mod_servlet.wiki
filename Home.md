###C++ Servlet API and container

This is where meet simplicity of Servlet API, power of C++ and performance of Apache2 httpd server!

This is my attempt to implement C++ API for server side web development based on Java Servlet API as an Apache module.

The features of Java Servlet API implemented in __mod_servlet__

- Servlets;
- Filters;
- Sessions;
- Cookies;
- Redirects
- Server side forwards and includes;
- SSL related information;
- Request streams, including multipart uploads;
- Serving static content from web application;
- and probably a lot of other stuff I cannot remember now.

Want to see how simple servlet looks like? Check it [here](First-mod_servlet-application). You also get with it [exceptional performance](mod_servlet-and-Java-Servlets-Performance-comparison). Interested?

You'll need to [build and install it](Build-Instructions) first.

And here are usefull links:

- [Programming Guide](mod_servlet-programming-guide)
- [Apache2 configuration](Apache2-server-configuration)
- [__mod_servlet__ API reference](https://novalexei.github.io/mod_servlet/html/index.html)
- [Deployment descriptor (_web.xml_) reference](web.xml-reference)
- [Build Instructions](Build-Instructions)
- [Quick performance comparison of __mod_servlet__ and Java Servlets](mod_servlet-and-Java-Servlets-Performance-comparison)
- [Web application configuration reference](web.xml-reference)
