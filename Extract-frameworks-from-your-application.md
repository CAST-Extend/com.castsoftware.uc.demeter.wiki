# Extract custom frameworks in your applications 

Custom frameworks are part of a company's development environment and it's important to keep a view on them. Newcomer's onboarding, application discovery, framework modernization, use cases are infinite and Demeter is here to help you extracting these informations.

## Extract the framework under a new Level 5

With demeter, extracting frameworks and displaying them on the Level 5 view is a matter of seconds. 
Once your framework is identified, extract it in a few simple steps :

>
> ⚠️ Since Demeter 2.3.x The identifier for level grouping has been changed to **$l_**
>

![Walkthrough framework extraction](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/Level5Grouping.gif)

- Select, using the Lasso selection tool ( recommend ) or the rectangle selection tool, the objects in your application that you want to extract
- Add a tag prefixed by _$l__ Example : _$l_My custom framework_. You'll need to replace "My custom framework" by your framework / group name.  
⚠️ _The name can contain spaces, letters and numbers._
- Open the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :   
    `CALL demeter.group.levels("MyApplicationName");`  

💡 Replace "MyApplicationName" by the name of the application you are actually working on. You can find this information in CAST Imaging by looking at the URL displayed. Example : IMAGING_SERVER_ADDRESS/imaging/home/**MyApplicationName**/Applicationlayer/level/Level5. ⚠️ The name of the application is case-sensitive.  
Then press enter, or click on the "play button icon" at the very right of the console.

![Cypher command launch](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/TypeGroupCommand.PNG)  


### Once it's done, the console should display a similar result :  
 

![Cypher Result](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/GroupResults.PNG)  


🐞 If you don't see this result appear, please open an issue on Github and describe the steps taken.

### If you now go back to the Level 5 view in CAST Imaging you should see your new framework :  


![Grouped objects to new level 5](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/blob/master/doc/img/GroupedFramework.PNG)


## Undo your operations

For some reasons, you may want to rollback your operations.
To do this, go to the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :  
`CALL demeter.undo.levels("MyApplicationName")`  
⚠️ On large application, this operation can ask few minutes before completion  
If the operation is successful, the Level 5 in CAST Imaging should be back to its original state