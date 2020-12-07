# Automatize Demeter's operations with Demeter Daemon

This daemon will monitor changes in the CAST IMAGING database, in order to perform actions based on the tags you create.  
By running the daemon, you will automatically merge your communities identified by the tags prefixed with _Dm_gl__ under a new level 5  

The Demeter daemon is available as a compiled binary for Windows x64 Architecture when you download the extension for CAST Extend.  
By default, its name should be "_Demeter_Daemon_vX.X.X.exe_", the X depending on the current version of the Demeter daemon.  

For Linux and Mac OS users, you can find the source of the daemon on this Github, to compile it for your platform.  
      
You can run this daemon without parameters. By default, the logs will be stored in the _./logs_ folder of the daemon repository.  
To avoid any impact on your performance, by default the daemon will run its routine every two seconds. You can change this frequency by passing these new values as a parameter when launching the daemon.  

## Options for the daemon :                                                                                   
   - verbose: Print info level logs in the console  
   - refresh _value_: Change the default refresh rate of the daemon (⚠️ This value is in milliseconds! ) 

## Example of use :  
```bash
./Demeter_Daemon_v1.0.0.exe -verbose -refresh 500
```  
This example will launch the daemon with the maximum level of verbosity, and a verification of your tags every 500 milliseconds 

## Change the configuration of the Daemon

Along with the Daemon executable, you can find the config file of the process. 
It should look like this :  

```json
{
    "neo4j": {
    	"url": "bolt://localhost:7687",
    	"username": "_neo4j_user_",
    	"password": "_neo4j_password_",
    	"encrypted": false
    },
	"demeter": {
		"levelTag": "Dm_gl_",
		"moduleTag": "Dm_gm_"
	},
    "refreshRate": 2000
}
```

If you modified the credentials of your Neo4j instance, you can replace those values in the configuration file to let the Daemon access your database.  
In the _url_ parameter you'll need to specify the URL of the Neo4j Bolt Server, which will be the URL of your Neo4J server with the port "7687" by default. 

