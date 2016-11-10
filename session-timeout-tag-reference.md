#####\<session-timeout\>

The session timeout tag provides a way to specify the timeout for HTTP sessions, overriding the default time
 of __mod_servlet__ (30 minutes).

The value between the tags is specified in minutes.

Example, to set timeout to 2 hours:

```xml
<session-config>
    <session-timeout>120</session-timeout>
</session-config>
```

[To _web.xml_ reference page](web.xml-reference)