# Hello World

1. [Install Framework](https://github.com/cargopooling-inc/mvc/wiki/Install)
2. [Configure Application.cfc](https://github.com/cargopooling-inc/mvc/wiki/Application.cfc)
3. [Create ModelGlue XML](https://github.com/cargopooling-inc/mvc/wiki/ModelGlue-XML)
4. Create index.cfm file into the root
5. Create a Controller
6. Create two files into views location folder (main.cfm, body.cfm)

**Application.cfc**

```
component extends="mvc.DJango"{

    this.name = "helloworldmg";
    this.sessionmanagement = "true";

    this.mvc_configurations.viewLocation = "/examples/helloworldmg/views/";
    this.mvc_configurations.configurationClass="mvc.util.configuration.ModelGlueXmlConfiguration";
    this.mvc_configurations.configurationXml="config/ModelGlue.xml";
    this.mvc_configurations.developmentMode=true;
    this.mvc_configurations.cacheAdapter="mvc.util.adapters.DefaultCacheAdapter";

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

**index.cfm**

```
<cfprocessingdirective pageEncoding="utf-8"/>
<cfinclude template="/mvc/Framework.cfm" />
```

**ModelGlue.xml**

```
<modelglue>

	<controllers>

        <controller name="controller" type="examples.helloworldmg.controller.Controller">
            
            <event-listener message="sayHello" function="sayHello"/>
            
        </controller>

	</controllers>

	<event-handlers>

		<event-handler name="home" access="public">
            
			<views>
				<include name="body" template="body.cfm" />
			</views>
            
			<results>
				<result do="main"/>
			</results>
            
		</event-handler>

		<event-handler name="say.hello" access="public">
            
            <broadcasts>
                <message name="sayHello"/>
            </broadcasts>
            
			<results>
				<result do="home" redirect="false"/>
			</results>
            
		</event-handler>

        <event-handler name="main" access="private">

			<views>
				<include name="main" template="main.cfm" />
			</views>

		</event-handler>
		
	</event-handlers>
	
</modelglue>
```

**Controller**
```
component extends="mvc.core.Controller" {

    public void function sayHello( required Any event ){

        var user = new examples.helloworldmg.model.bean.User();
        
        user.setName( event.getValue( 'name' ) );
        
        event.setValue( 'hello.message', user );

    }

}
```

**Views**

```
<!--- main.cfm --->

<cfprocessingdirective pageEncoding="utf-8" />
<cfoutput>
#event.getView('body')#
</cfoutput>
```

```
<!--- body.cfm --->

<cfprocessingdirective pageEncoding="utf-8" />
<cfoutput>
<!DOCTYPE html>
<html>

    <head>

    </head>

    <body>

        <cfif event.exists('hello.message')>

        <h1>Hello #event.getValue('hello.message').getName()# !</h1>

        </cfif>

        <form action="index.cfm?event=say.hello" method="post">

            <input type="text" name="name" value="" />

            <input type="submit" value="Say Hello">

        </form>

    </body>
</html>
</cfoutput>
```