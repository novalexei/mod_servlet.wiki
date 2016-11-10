###web.xml Reference for mod_servlet

####_Introduction_

The _web.xml_ Deployment Descriptor file describes how to deploy a web application in __mod_servlet__ container

This file is required for every application you deploy on __mod_servlet__.

The location of the file is always the same: `application-root/WEB-INF/web.xml`

At minimum, the file needs to contain an XML descriptor and an opening and closing \<[web-app](#url-pattern)\> tag.

- \<[web-app](web-app-ref)\>
  - \<[servlet](servlet-ref)\>
    - \<[servlet-name](servlet-name-ref)\>
    - \<[servlet-factory](servlet-factory-ref)\>
    - \<[init-param](init-param-ref)\>
      - \<[param-name](param-name-ref)\>
      - \<[param-value](param-value-ref)\>
    - \<[load-on-startup](load-on-startup-ref)\>
  - \<[filter](filter-ref)\>
    - \<[filter-name](filter-name-ref)\>
    - \<[filter-factory](filter-factory-ref)\>
    - \<[init-param](init-param-ref)\>
      - \<[param-name](param-name-ref)\>
      - \<[param-value](param-value-ref)\>
  - \<[servlet-mapping](servlet-mapping-ref)\>
    - \<[servlet-name](servlet-name-ref)\>
    - \<[url-pattern](url-pattern-ref)\>
  - \<[filter-mapping](filter-mapping-ref)\>
    - \<[filter-name](filter-name-ref)\>
    - \<[url-pattern](url-pattern-ref)\>
    - \<[servlet-name](servlet-name-ref)\>
  - \<[session-config](session-config-ref)\>
    - \<[session-timeout](session-timeout-ref)\>
  - \<[error-page](error-page-ref)\>
    - \<[error-code](error-code-ref)\>
    - \<[location](location-ref)\>
