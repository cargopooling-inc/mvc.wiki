# How to configure Application.cfc

1 Open the Application.cfc and extends mvc.DJango
```
component extends="mvc.DJango"{
}
```

2 customize the [frameworks parameters](https://github.com/cargopooling-inc/mvc/wiki/frameworks-parameters)

```
this.mvc_configurations = {

        urlManager="mvc.util.url.URLManager",
        viewLocation= "./views/",
        eventName="event",
        errorEvent="exception",
        errorEventStatus="500",
        missingEvent="not-found",
        missingEventStatus="404",
        defaultEventStatus="200",
        defaultEvent="home",
        reloadKey="init",
        reloadPassword="true",
        configurationClass="mvc.util.configuration.XmlConfiguration",
        configurationXml="config/mvc.xml",
        cacheAdapter="mvc.util.adapters.DefaultCacheAdapter",
        cacheConfigurationFile="/mvc/util/adapters/cache.xml",
        cacheDefaultTimeout=30,
        cacheDefaultSweep=30,
        flushCache='flush',
        paramsPattern='event',
        host='',
        loggerClass="mvc.util.log.Logger",
        developmentMode=true,
        beanFactoryAdapter="mvc.util.adapters.BeanFactoryAdapter",
        beanFactoryAdapterScope="request",
        beanFactoryAdapterVar="mvc_beanFactory"

};
```

3 configure Application.cfc events

```
component extends="mvc.DJango"{

    function onRequestStart(){
        super.onRequestStart();
    }

    function onSessionStart(){
        super.onSessionstart();
    }

    function onSessionEnd(){
        super.onSessionEnd();
    }

    function onApplicationStart(){
        super.onApplicationStart();
    }

}
```


***

**Parents**:[Configuration](https://github.com/cargopooling-inc/mvc/wiki/Configuration)