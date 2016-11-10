####\<mime-type\>

Specifies the MIME type in a <[mime-mapping](mime-mapping-tag-reference)\> element.

The value should be specified in lower case, as with all MIME types.

Example:

```xml
<!-- Send PQZ files as application/octet-stream --> 
<!-- So the user is asked to download the file --> 
<mime-mapping> 
    <extension>pqz</extension> 
    <mime-type>application/octet-stream</mime-type> 
</mime-mapping>
```

[To _web.xml_ reference page](web.xml-reference)