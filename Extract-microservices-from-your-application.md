## Have more control over your applications and visualize your micro-services  

At the very beginning, we had the Monolith. Over the years, we have come to the conclusion that all these huge applications were hardly maintainable, but even more that they hardly fit the needs of today's market.
So we had to explode these monolithic applications into much smaller applications and we found that it was difficult, time-consuming and, without a proper view of the application, almost impossible.

With the power of Imaging and Demeter you'll have the good tools to empower you during this journey.
Demeter offers the ability to group objects present in your biggest transactions under a single node, and helps you to quickly identify how to extract those transactions from your application, and turn them into independants microservices.

## Group a transaction using demeter 

Once you identified the transaction to extract, go to the Transaction :  
![CAST Imaging Transaction](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/transaction.PNG)  

Expand the transaction to display all the objects. Select all the objects in the transaction using the _selection tools_ ( Rectangle or Lasso tool ) and add a tag prefixed by _$l__ Example : _$l_My microservice_ The name after the prefix will be the name displayed in your new label  
⚠️ _The name can contain spaces, letters and numbers._

>
> ⚠️ Since Demeter 2.3.x The identifier for level grouping has been changed to **$l_**
>

![Demeter Tag](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/Microservice_tag.PNG)


Open the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :  
`CALL demeter.group.levels("MyApplicationName");`  

💡 Replace "MyApplicationName" by the name of the application you are actually working on. You can find this information in CAST Imaging by looking at the URL displayed. Example : IMAGING_SERVER_ADDRESS/imaging/home/**MyApplicationName**/Applicationlayer/level/Level5. ⚠️ The name of the application is case-sensitive.  
Then press enter, or click on the "play button icon" at the very right of the console.

If the operation is successful, you should see your microservice on your CAST Imaging Level 5 view.  
⚠️ Sometimes, you'll have to refresh your browser windows.  


![Grouped Microservice](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.demeter/master/doc/img/GroupedMicroservice.PNG)

## Undo your operations

For some reasons, you may want to rollback your operations.
To do this, go to the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :  
`CALL demeter.undo.levels("MyApplicationName")`  
  
⚠️ On large application, this operation can ask few minutes before completion  
If the operation is successful, the Level 5 in CAST Imaging should be back to its original state
