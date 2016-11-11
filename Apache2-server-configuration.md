###Apache2 server configuration.

OK, now when __mod_servlet__ is built and installed into you _Apache2 httpd server_ you need to configure it properly. Let's start from _httpd.conf_

####_httpd.conf_

The _Apache2 httpd_ configuration file usually located in _conf_ directory of your server and called _httpd.conf_. If it is not so check out your documentation. In that file we will need:

1. Load module:

   ```
   LoadModule servlet_module modules/mod_servlet.so
   ```

2. Configure module location:

   ```xml
   <Location "/">
       SetHandler servlet
   </Location>
   ```

   In this example I configured all requests (starting from root "/") will go to __mod_servlet__, but you can limit it to your liking.

3. Limit number of Apache processes to 1.

   This is optional but highly recommended step. Use threads instead of processes. This problem with processes is that you'll need to make an effort to synchronize you web application data between processes. It is seldom trivial. Currently __mod_servlet__ doesn't share [http_session](https://novalexei.github.io/mod_servlet/html/classservlet_1_1http__session.html) instances between different processes.

   In order to limit the number of processes you'll need to configure the [MPM (Multi-Processing Module)](https://httpd.apache.org/docs/2.4/mpm.html) to run on single process. See the relevant documentation. For [event MPM](https://httpd.apache.org/docs/2.4/mod/event.html) this configuration will look in _httpd.conf_ something like this:

   ```xml
   <IfModule mpm_event_module>
       StartServers             1
       ServerLimit              1
       MinSpareThreads         10
       MaxSpareThreads         64
       ThreadLimit            400
       ThreadsPerChild         64
       MaxRequestWorkers       64
       MaxConnectionsPerChild   0
   </IfModule>
   ```

4. SSL configuration.

   This is only relevant if you're using SSL (which you really should). _Apache2 mod_ssl_ should be configured to produce environment variables in order for [SSL_information](https://novalexei.github.io/mod_servlet/html/classservlet_1_1SSL__information.html) to be available in the application.

   ```
   SSLOptions +StdEnvVars +ExportCertData
   ```

   Full __mod_ssl__ documentation you can find [here](http://httpd.apache.org/docs/current/mod/mod_ssl.html)

5. mod_servlet specific configuration. There are two configuration directives which can be used in _httpd.conf_ file:

   * __WebAppRoot__ - location of root directory where web applications will be deployed. It can be either absolute or relative, in which case it will be resolved against _Apache2_ server root.
   * __ServletConfigurationFile__ (optional) - location of configuration file for __mod_servlet__. It can be wither absolute or relative, in which case it will be resolved against _Apache2_ server root. If this directive is not found the default location `${WebAppRoot}/servlet.ini`. [Full reference for _servlet.ini_ file](servlet.ini-reference).

####Environment.

Usually after above configuration you can start _Apache2_ httpd server and use __mod_servlet__. But the chances are, you'll see something like this:

```
httpd: Syntax error on line 154 of /opt/favordata/apache-httpd/2.4/conf/httpd.conf: Cannot load modules/mod_servlet.so into server: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.22' not found (required by /opt/favordata/apache-httpd/2.4/modules/mod_servlet.so)
```

If you didn't see it, stop reading and go celebrate. Otherwise read on. This error means that _Apache2_ server doesn't see all the shared libraries used by __mod_servlet__ and usually it happens when you compiled the module with custom C++ compiler (see ["mod_servlet build instructions"](Build-Instructions)). For example, if you compiled it with flag `-DCMAKE_CXX_COMPILER=/home/me/gcc/6.1.0/bin/g++`, than _Apache2_ httpd will want to have an access to the libraries of this compiler. There are two ways to fix it:

1. Set `LD_LIBRARY_PATH` (or whatever voodoo you do on Windows):

   ```
   export LD_LIBRARY_PATH=/home/me/gcc/6.1.0/lib:$LD_LIBRARY_PATH
   ```

2. Just add all the necessary libraries to _Apache2_ lib. Find in your _Apache2_ server root directory `lib` (if it's not there, create it) and copy or link there the libraries (for _g++_ it is usually libstdc++.so)
