###Authentication guide

Authentication is what nearly every web application requires. Java Servlet containers provide several types of authentication. __mod_servlet__ by itself doesn't implement any authentication methods. But _Apache2__ server does and __mod_servlet__ seamlessly pick up this information. _Apache2_ has a number of modules to handle authentication: [mod_auth_basic](https://httpd.apache.org/docs/2.4/mod/mod_auth_basic.html), [mod_auth_digest](https://httpd.apache.org/docs/2.4/mod/mod_auth_digest.html), [mod_auth_form](https://httpd.apache.org/docs/2.4/mod/mod_auth_form.html) and bunch of others, including database ones.

Let's try to configure web site with secure area. To do this we will use the simplest basic authentication.

1. First, generate password file:

   ```shell
   htpasswd -c /path/to/my/passwdfile user1
   ```

2. Configure [_httpd.conf_](Apache2-server-configuration) file.

   2.1 Make sure _auth_basic_module_ enabled:

    ```xml
    LoadModule auth_basic_module modules/mod_auth_basic.so
    ```

   2.2 In the `Location` section [where we set](Apache2-server-configuration) `SetHandler servlet` add these instructions:

   ```xml
   AuthType basic
   AuthName "private area"
   AuthBasicProvider file
   AuthUserFile /opt/favordata/apache-httpd/2.4/webapps/passwdfile
   Require valid-user
   ```

Now the server is ready to authenticate you. But before that we need a servlet to see our authentication information:

```cpp
class check_principal_servlet : public http_servlet
{
public:
    void do_get(http_request& req, http_response& resp) override
    {
        auto p = req.get_session().get_principal();
        resp.set_content_type("text/html");
        std::ostream &out = resp.get_output_stream();
        out << "<!DOCTYPE html>\n"
               "<html>\n"
               "<head>\n"
               "<title>Simple servlet</title>\n"
               "</head>\n"
               "<body>\n"
               "<p>Request path is: " << req.get_path_info() << "</p>";
        if (p) out << "<p>Session principal is: " << p->get_name() << "</p>\n";
        else out << "<p>No session principal</p>\n";
        out << "</body>\n"
               "</html>\n";
    }
}
SERVLET_EXPORT(checkPrincipalServlet, check_principal_servlet)
```

As you can see this servlet reports current request URL and authenticated principal name if it exists. Compile and install this servlet. Remove all other servlets and filters form _web.xml_ deployment descriptor. Restart _Apache_ server and go to the servlet's URL.

If you followed previous steps meticulously you'll see the login dialog. Enter user and password you created on the step `1.` and you will be let in. On the servlet page you should see the name of user you've just entered.

Victory! If you got this far you are ready to write [Custom Authentication Filter](Custom-Authentication-Filter)

[To The Programming Guide](mod_servlet-programming-guide)