### General Advice

Let me give you some advice which might save you some time, and maybe even will let you avoid some unnecessary crushes.

1. Avoid name clashes. When you have multiple web application make sure they don't have classes or factory methods with the same name. __mod_servlet__ loads symbols from shared libraries into the common space. With classes it is easy to avoid with _namespaces_, but factory methods are declared as `extern "C"` hence they don't have any namespace. Be careful.

2. Complex web applications will require various dependencies. There are two ways to hadle dependencies so that they could be found in run time:

 1. One way would be to use an environment variable (like `LD_LIBRARY_PATH` on UNIX systems) or to copy the dependency library in a library directory where it can be found by the running application (like `lib` under _Apache2 httpd_ server root);

 2. You also can compile  your web application with `'-Wl,-rpath=$ORIGIN'` flag as I recommended in the [beginning of the tutorial](First-mod_servlet-application) and to put dependency libraries to the `lib` of your web application directory.

  The second way seems to be cleaner, because it will contain the whole application including dependencies inside of deployed webapp directory. But sometimes it makes sence to keep some commonly used libraries (like XML or JSON parsers, database libraries, etc) in the place accessible from all webapps.

3. Use [logging](Logging-in-a-web-application) always. It is easy to use and log files are invaluable source of information when the application misfunctions.

4. Configure _Apache2 httpd_ server to use only one child process with multiple threads. This way there will be no need to synchronize data between processes, which is very complex thing to do. Currently, __mod_servlet__ doesn't support session objects shared between processes. If you still want to use multiple processes setup, make sure that you either don't use sessions, or you have your own interprocess synchronized implementation for sessions (you still can use sessionID which you get from [http_session](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__session.html), because they are based on cookies and delivered in every request). But the sessions are not the only objects which require interprocess synchronization. All types of caches, mutable static or global variables, etc need it too. Does it really worth it?

5. Use SSL with dynamic content. _Apache2 httpd_ server supports SSL with [mod_ssl](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html). It [performs very well](mod_servlet-and-Java-Servlets-Performance-comparison). No dynamic application which requires any king of authentication should be deployed without SSL. Also your servlets and filters have access to a lot of [SSL related information](https://novalexei.github.io/mod_servlet/html/classservlet_1_1SSL__information.html).

6. A lot of methods in [mod_servlet API](https://novalexei.github.io/mod_servlet/html/index.html) return proposed for C++17 `string_view`. It is important to remember that these are just views to strings with a lifetime of a request. So if you want to cache them - copy to `std::string` or other appropriate container first.

Looks like this is it. Want to try servlets for your own web application? Good luck, but don't forget to share with me your experience with __mod_servlet__.

[To The Programming Guide](mod_servlet-programming-guide)