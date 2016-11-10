#####\<mime-mapping\>

This tag defines a mapping between a file extension and a MIME type.

The __mod_servlet__ will provide defaults for the main file types. This tag can be used to extend or modify that list.

There are two required subelements as follows:

- \<[extension](extension-tag-reference)\> - file extension (no leading dot), examples: _xls_, _pdf_
- \<[mime-type](mime-type-tag-reference)\> - a mime type, eg: _application/vnd.ms-excel_ or _text/html_

[To _web.xml_ reference page](web.xml-reference)