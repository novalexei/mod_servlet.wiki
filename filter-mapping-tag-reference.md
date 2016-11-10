#####\<filter-mapping\>

This tag specifies a filter name, and either a URL mapping or servlet name, for a filter that has been defined with the \<[filter](filter-tag-reference)\> tag.

Multiple filter-mapping tags can be specified for a single \<[filter](filter-tag-reference)\>, providing different URL patterns. See the \<[url-pattern](url-pattern-tag-reference)\> tag for examples.

A filter-mapping must not be defined in _web.xml_ before the matching filter entry.

The filter-mapping has two required elements:

- \<[filter-name](filter-name-tag-reference)\> - the filter name, as specified in the \<[filter-name](filter-name-tag-reference)\> element of the \<[filter](filter-tag-reference)\> tag
- One of the following:
 - \<[url-pattern](url-pattern-tag-reference)\> - the URL pattern on which this servlet will be invoked
 - \<[servlet-name](servlet-name-tag-reference)\> - the name of servlet on which this servlet will be invoked

The filters will be chained in the same order they appear in _web.xml_ file, firsts all the filters with \<[url-pattern](url-pattern-tag-reference)\> matching the request URL and after ones with \<[servlet-name](servlet-name-tag-reference)\> matching the current request servlet.

[To _web.xml_ reference page](web.xml-reference)