## Extract custom modules

With the Demeter extension, you can remodel your module views in order to get more customization. That is especially helpful when you're trying to modernize the entire structure of the application, to get a better and clearer view of what you want to achieve.

To do this, you'll need to :

- Select, using the Lasso selection tool ( recommend ) or the rectangle selection tool, the objects in your application that you want to extract to a new module
- Add a tag prefixed by _Dm_gm__ Example : _Dm_gl_My custom module. You'll need to replace "My custom module" by your module name.   
⚠️  The Module tag is similar to the tag invoking level grouping, make sure you execute the correct one.

  ⚠️ _The name can contain spaces, letters and numbers._
- Open the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :   
    `CALL demeter.group.modules("MyApplicationName");`  

Example of usage:  
![Cypher command launch](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/CommandGroupModule.png)  

Example of results:   
![Result of the Cypher command](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/ModuleResults.png)


🐞 If you don't see a similar result appear, please open an issue on Github and describe the steps taken.

### You can now go back to the Module view ( refresh the page if necessary ) in CAST Imaging. You should see your new module:  

![New module view](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/GroupedModule.png)

## Undo your operations

The undoing of modules will come in the next version of the extension !