# 🌱 Demeter : Intelligence for CAST Imaging

## Description 

The Demeter is a project whose ambition is to industrialize the actions on Imaging.
Make it easy to check for application configuration issues, quickly address a list of use cases and get statistics allowing you to get a deeper and clearer view of your application.

It will allow you to quickly get the information you want from Imaging through the creation of Tag and Document.
Furthermore, the extension includes a module to generate a report based on what has been detected inside your application, to help you refine your approach.

The Tagging-Extension comes as an extension for the Neo4j Database with its own enriched knowledge database.

## Compatibility
### CAST Imaging compatibility
This extension was tested on CAST Imaging 2.0, 2.1.0 & 2.2.0 .  
It necessitates the version 4.0 or superior of the Neo4j database 


## How to install the extension

_For more information, please refer to the ["Install the extension" page](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/wiki/Install-the-extension)_

## How to use the extension

_For more information, please refer to the ["Use the Demeter Extension" page](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/wiki/Use-the-Demeter-extension)_


## Known issues
- During an object's grouping, the new level created will have no icon

## Release Notes
### Version 2.4.0 : Modules & Architecture views
- You can now create Modules and architecture view in CAST Imaging with Demeter
- Better API for the Atlas Extensions 
- Various stability fix 

### Version 2.3.3 : Hot fixes
- Bug involving the change of path 
- Atlas extension ready ✅ 
- The default grouping tags were changed :   
   - To group levels : $l_
   - To group modules : $m_

### Version 2.3.2 : Hot fixes 
- Better API allowing a connection to the Atlas Web platform
- Hot Fix : Application with a dash in the name are now processed correctly
- New installer with deployments scripts

### Version 2.3.0
- Module Grouping and new tutorial [here](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/wiki/Extract-a-new-module)
- Better API allowing a connection to the Atlas Web platform
- Undo the Level grouping
### Version 2.2.0
- Daemon : Daemonized version of Demeter, allowing real-time  interaction with the user. The Daemon will perfom action and launch command in background, to make the UX more interactive.  
- Level 5 Grouping. You can now group Level 5 nodes by adding a tag prefixed by  "Dmg_" to the object you want to group.   
Node grouped together will form a new Level 5 with the name provided in parameter, allowing extraction of frameworks to be displayed on the level 5 view
- Microservices extraction, by grouping objects in a transaction. The microservice will be displayed on the level 5 view
- Undo of your actions. You can through cypher command line undo the action made on the level 5 view, to get the original view back. 
### Version 2.0.0 
- New knowledge base
- DocumentIt support
- Better report generation

## Contributing to the project 

Any help or recommendations regarding this project will be welcome and appreciated.
Feel free to get in touch with me on Github!