###web.xml Reference for mod_servlet

####_Introduction_

The _web.xml_ Deployment Descriptor file describes how to deploy a web application in __mod_servlet__ container

This file is required for every application you deploy on __mod_servlet__.

The location of the file is always the same: `application-root/WEB-INF/web.xml`

At minimum, the file needs to contain an XML descriptor and an opening and closing \<[web-app](#url-pattern)\> tag.

- \<[web-app](web-app-tag-reference)\>
  - \<[servlet](servlet-tag-reference)\>
    - \<[servlet-name](servlet-name-tag-reference)\>
    - \<[servlet-factory](servlet-factory-tag-reference)\>
    - \<[init-param](init-param-tag-reference)\>
      - \<[param-name](param-name-tag-reference)\>
      - \<[param-value](param-value-tag-reference)\>
    - \<[load-on-startup](load-on-startup-tag-reference)\>
  - \<[filter](filter-tag-reference)\>
    - \<[filter-name](filter-name-tag-reference)\>
    - \<[filter-factory](filter-factory-tag-reference)\>
    - \<[init-param](init-param-tag-reference)\>
      - \<[param-name](param-name-tag-reference)\>
      - \<[param-value](param-value-tag-reference)\>
  - \<[servlet-mapping](servlet-mapping-tag-reference)\>
    - \<[servlet-name](servlet-name-tag-reference)\>
    - \<[url-pattern](url-pattern-tag-reference)\>
  - \<[filter-mapping](filter-mapping-tag-reference)\>
    - \<[filter-name](filter-name-tag-reference)\>
    - \<[url-pattern](url-pattern-tag-reference)\>
    - \<[servlet-name](servlet-name-tag-reference)\>
  - \<[session-config](session-config-tag-reference)\>
    - \<[session-timeout](session-timeout-tag-reference)\>
  - \<[error-page](error-page-tag-reference)\>
    - \<[error-code](error-code-tag-reference)\>
    - \<[location](location-tag-reference)\>
