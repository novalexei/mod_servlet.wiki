### Single Sign-On

So what is this Single Sign-On everyone is bragging about? Well naturally this is such authentication service that lets a user to login only once to access multiple applications. Sometimes it can be useful feature. So, how do we get it in __mod_servlet__?

Start with setting __share.sessions__ property in [servlet.ini](servlet.ini-reference) file to `true`. Then let's create new web application _login_ (doesn't really matter the name) deploy there the shared library with `auth_filter` written in [previous section](Custom-Authentication-Filter) without changes (Yep, you've heard it right - no changes). No _web.xml_ configuration in this web application is needed. Actually no _web.xml_ file required at all, delete it.

Then create two (or more, if you wish) web applications with `check_principal_servlet` from [Authentication](Authentication-guide) section (but rename them and factory methods for each web application to avoid name clash). In each application in _web.xml_ have the same configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app>
    <servlet>
        <servlet-name>PrincipalServlet</servlet-name>
        <servlet-factory>libprincipal.so:principalServlet</servlet-factory>
    </servlet>
    <filter>
        <filter-name>AuthFilter</filter-name>
        <filter-factory>libauth.so(login):authFilter</filter-factory>
    </filter>

    <servlet-mapping>
        <servlet-name>PrincipalServlet</servlet-name>
        <url-pattern>/*</url-pattern>
    </servlet-mapping>
    <filter-mapping>
        <filter-name>AuthFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
</web-app>
```

Actually it is very similar to what you had in [previous section](Custom-Authentication-Filter) with only one small modification:

```xml
        <filter-factory>libauth.so(login):authFilter</filter-factory>
```

This `(login)` part. It instructs the container instead of trying to locate that library in the same web application, to search it in different one (`login` in this case). And this is it. Now every web application for which we configured _authFilter_ this way will find it in `login` web application directory and with sessions shared between applications everything will work. Try it.

Isn't it time to have some [fun with JSON](Exchanging-JSON-with-client)?

[To The Programming Guide](mod_servlet-programming-guide)