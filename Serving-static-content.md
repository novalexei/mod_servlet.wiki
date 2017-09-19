### Serving static content

It is seldom when the web site is 100% dynamic. Usually there is a static content also. There are plenty  of _http_ files, javascript, Style Sheets, images and other content which is easier to store on disc instead of generating them on the fly. Fortunately it easy to serve this type of content together with servlets.

There are two ways to do this:

1. If __mod_servlet__ didn't find any servlets mapped to the requested URL, it will try to locate file in that path, and if found it'll serve it.

2. You can configure extensions of the resources to be served statically in [_web.xml_ deployment descriptor](web.xml-reference).

Let's add to out _web.xml_ file in _tutorial_ web application the following section:

```xml
    <servlet-mapping>
        <servlet-name>default</servlet-name>
        <url-pattern>*.html</url-pattern>
    </servlet-mapping>
```

Servlet name _"default"_ refers to special servlet which takes control when there are no other servlets found. For real application you'll probably want to add also mappings for _"*.js"_, _"*.css"_, _"*.jpg"_, etc. but for now it'll suffice. Now copy some html file (for example _example.html_) to your _tutorial_ web application directory, restart the server and try to go to URL `http://localhost/tutorial/example.html` and you'll see it's contents in the browser window. You also can configure the __mod_servlet__ to serve files from Apache document root rather than web application directory. For more information see __translate.filepath__ property in [servlet.ini documentation](servlet.ini-reference)

Now let's [take a closer look at request input and file uploading](Input-streams-and-File-upload).

[To The Programming Guide](https://github.com/novalexei/mod_servlet/wiki/mod_servlet-programming-guide)