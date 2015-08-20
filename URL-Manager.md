# URL Manager

[**URLManager.cfc**](https://github.com/cargopooling-inc/mvc/blob/master/mvc/util/url/URLManager.cfc)
build a query string with function **linkTo()**

[**SESURLManager.cfc**](https://github.com/cargopooling-inc/mvc/blob/master/mvc/util/url/SESURLManager.cfc)
build a Search Engine Safe URL with function **linkTo()**

```
<a href="#event.linkTo( event="event.name", 
                        append="param1,param2,param3", 
                        anchor="add an anchor",
                        params={param1="a",param2="b",param3="c"},
                        host="http://www.site.ext",
                        paramsPattern="param1>param2>param3>event" )#">MyLink</a>

----------------------------------------------------------------------------------------------------------------

Result: <a href="http://www.site.ext/index.cfm?event=event.name&param1=a&param2=b&param3=c">MyLink</a>

Result: <a href="http://www.site.ext/a/b/c/event.name">MyLink</a>
```

***
**Parents**: [frameworks parameters](https://github.com/cargopooling-inc/mvc/wiki/frameworks-parameters)