###web.xml Reference for mod_servlet

####_Introduction_

The _web.xml_ Deployment Descriptor file describes how to deploy a web application in __mod_servlet__ container

This file is required for every application you deploy on __mod_servlet__.

The location of the file is always the same: `application-root/WEB-INF/web.xml`

At minimum, the file needs to contain an XML descriptor and an opening and closing \<[web-app](#url-pattern)\> tag.

- \<[web-app](web-app-reference)\>
  - \<[servlet](servlet-reference)\>
    - \<[servlet-name](servlet-name-reference)\>
    - \<[servlet-factory](servlet-factory-reference)\>
    - \<[init-param](init-param-reference)\>
      - \<[param-name](param-name-reference)\>
      - \<[param-value](param-value-reference)\>
    - \<[load-on-startup](load-on-startup-reference)\>
  - \<[filter](filter-reference)\>
    - \<[filter-name](filter-name-reference)\>
    - \<[filter-factory](filter-factory-reference)\>
    - \<[init-param](init-param-reference)\>
      - \<[param-name](param-name-reference)\>
      - \<[param-value](param-value-reference)\>
  - \<[servlet-mapping](servlet-mapping-reference)\>
    - \<[servlet-name](servlet-name-reference)\>
    - \<[url-pattern](url-pattern-reference)\>
  - \<[filter-mapping](filter-mapping-reference)\>
    - \<[filter-name](filter-name-reference)\>
    - \<[url-pattern](url-pattern-reference)\>
    - \<[servlet-name](servlet-name-reference)\>
  - \<[session-config](session-config-reference)\>
    - \<[session-timeout](session-timeout-reference)\>
  - \<[error-page](error-page-reference)\>
    - \<[error-code](error-code-reference)\>
    - \<[location](location-reference)\>
