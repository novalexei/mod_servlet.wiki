###Dynamic content

Now let's do something more dynamic. We will write servlet which will ask our name and address us by it. New class end export instruction will look like this:

```cpp
class tutorial_2_servlet : public http_servlet
{
public:
    void do_get(http_request& req, http_response& resp) override
    {
        resp.set_content_type("text/html");
        std::ostream &out = resp.get_output_stream();
        auto name = req.get_parameter("t2-name");
        out << "<!DOCTYPE html>\n"
               "<html>\n"
               "<head>\n"
               "<title>Conversation</title>\n"
               "</head>\n"
               "<body>\n"
               "<form action=\"\">\n"
               "<p>- What is your name?</p>\n"
               "<p>- My name is <input type=\"text\" name=\"t2-name\" value=\"";
        if (name) out << name;
        out << "\"/><input type=\"submit\" value=\"Say\"/></p>\n";
        if (name) out << "<p>- Hello, " << name << ".</p>\n";
        out << "</form>\n"
               "</body>\n"
               "</html>\n";
    }
};

SERVLET_EXPORT(tutorial2Servlet, tutorial_2_servlet)
```

What makes difference here is the line:

```cpp
        auto name = req.get_parameter("t2-name");
```

This line requests request parameter with a given name. "t2-name" is the name of the field in the form which we generated right there in the very same servlet. This form will be returned to the client browser and submit the field to the same servlet once "Say!" button is pressed.

I believe you should still remember how to build, deploy, configure and run it from the information we already covered in [previous section](First-mod_servlet-application).

Now servlet talks to us and reacts to our input. But we still transfer all the information via _GET_ request, which means the information encoded right into URL. What about streaming field in _POST_ request?

_POST_ request instead of sending information encoded into URL can directly stream it to the server.

Let's now rewrite this servlet to use _POST_ data transfer instead of _GET_. In order to do that we will been modify out generated form from:

```cpp
               "<form action=\"\">\n"
```

to 

```cpp
               "<form method="POST" action=\"\">\n"
```

Also we could rename out method from `go_get` to `do_post`, but we still want to handle those _GET_ requests which arrive without _POST_ information (for example initial request, which most certainly will be _GET_). So instead we can just add this method to our class:

```cpp
    void do_post(http_request& req, http_response& resp) override
    {
        do_get(req, resp);
    }
```

And that's it! Now your servlet can hadle _POST_ requests. [http_request](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__request.html) is smart enough to figure out if this is a _POST_ request and retrieve the parameters from the input stream instead of URL.

In the [next section](Using-Session) we will find out what we can do with [http_session](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__session.html)

[To The Programming Guide](mod_servlet-programming-guide)