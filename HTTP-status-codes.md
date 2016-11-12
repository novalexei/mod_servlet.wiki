###HTTP status codes and error handling

Sun is not always shining and sometimes we encounter an error. In this case we can return some HTTP status code which will tell the client what's wrong. For the list and description of HTTP status codes you can refer [Section 10 of RFC2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html). They are also listed in fields of [http_response](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__response.html) class.

You can indicate which status code you want to return to the client by calling method [http_response::set_status](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__response.html).

As I already mentioned in [Redirect, Forward, Include](Redirect-forward-include) section, Apache server tries being smart and substitutes the raw error codes to its own error messages. Sometimes it is expected and sometimes not, but this is the way it is.

You also can throw an exception in the servlet body. This exception will be caught by __mod_servlet__ container, reported and HTTP status code 500 (Internal Server Error) will be returned.

And I believe we are ready to write some [Filters](First-mod_servlet-filter) now.

[To The Programming Guide](mod_servlet-programming-guide)