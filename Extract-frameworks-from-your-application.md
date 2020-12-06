# Extract custom frameworks in your applications 

Custom frameworks are part of a company's development environment and it's important to keep a view on them. Newcomer's onboarding, application discovery, framework modernization, use cases are infinite and Demeter is here to help you extracting these informations.

## Extract the framework under a new Level 5

With demeter, extracting frameworks and display them on the Level 5 view is a matter of seconds. 
Once your framework is identified, extract it in some simple steps :

![Walkthrough framework extraction](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/Level5Grouping.gif)

- Select using the Lasso selection tool ( recommend ) or the rectangle selection tool the objects in your application that you want to extract
- Add a tag prefixed by _Dm_gl__ Example : _Dm_gl_My custom framework_ 
⚠️ _The name can contain letter and number._
- Open the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type : 
    `CALL demeter.group.levels("MyApplication");`  
💡 Replace "MyApplication" by the name of the application you are actually working on. You can find this information in CAST Imaging by looking at the URL displayed. Example : IMAGING_SERVER_ADDRESS/imaging/home/**MyApplication**/Applicationlayer/level/Level5.  
⚠️ The name of the application is case-sensitive.  
Then press enter, or click on the "launch icon" at the right of the console
![Cypher command launch](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/TypeGroupCommand.PNG)