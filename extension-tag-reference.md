#####\<extension\>

Specifies the file extension in a \<[mime-mapping](mime-mapping-tag-reference)\> element.

The value should be specified in lower case, with no leading dot.

Example:

```xml
<!-- Send PQZ files as application/octet-stream so the user is asked to download the file --> 
<mime-mapping> 
    <extension>pqz</extension> 
    <mime-type>application/octet-stream</mime-type> 
</mime-mapping>
```

Parent Element(s)

- \<[mime-mapping](mime-mapping-tag-reference)\>

[To _web.xml_ reference page](web.xml-reference)