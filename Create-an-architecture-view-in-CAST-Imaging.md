With the Demeter extension you can now build custom architecture views in CAST Imaging to help better define an existing application architecture, or plan what need to be done in it.

### Before starting 

In Cast Imaging, an architecture view is composed of multiple elements called "subset".  
With the extension you can merge nodes that you will select under on of these subset.


### Select the nodes

Go to the application that you want to transform in CAST Imaging and apply the Demeter tag for the architectures view.  
To do so, select the nodes with the "select" or the "lasso" tool and add add the tag **$a_ViewName$NameSubset** and replace _ViewName_ by the name of your view where your subsets will be created and _Subset_ by the name of the subset where your nodes are going to be regrouped.
⚠️ By default the prefix of the tag is **$a_**, you can modify it in the properties of Demeter
👍  _The name can contain spaces, letters and numbers._

### Group the architecture views 
  
Once the tags are applied, open the Neo4J cypher console ( by default, the server is running on [localhost:7474](http://localhost:7474/) ) and type :   
    `CALL demeter.group.architectures("MyApplicationName");`  
Replace _MyApplicationName_ by the name of your application (the name appearing in the URL of Cast Imaging when you're viewing an application).

### Delete the architecture views

To delete a created architecture view, open the Neo4j cypher console and type:
`CALL demeter.delete.architectures.view("MyApplicationName", "nameOfTheView");`  

Replace _MyApplicationName_ by the name of your application (the name appearing in the URL of Cast Imaging when you're viewing an application) and _nameOfTheView_ by the name of the view created previously ( The name of the view appearing in the select box once in CAT Imaging)

### Delete the a specific subset ( To be changed in the future release )

To delete a specific subset in a architecture view, open the Neo4j cypher console and type:
`CALL demeter.delete.architectures.subset("MyApplicationName", "nameOfTheSubset");`  

Replace _MyApplicationName_ by the name of your application (the name appearing in the URL of Cast Imaging when you're viewing an application) and _nameOfTheSubset_ by the name of the subset created previously ( The name of the subset appearing when you're examining a view )

### Useful informations 

💡 You can add as many as subset you want to a view, even an existing one.
💡 If you give the same name of the view and subset to two groups of nodes, they'll be merged in the view


