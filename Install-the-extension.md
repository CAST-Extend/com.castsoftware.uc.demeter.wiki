# Install the Demeter Extension

## Step 1 : Download the extension  
Download the extension either from this repository or [CAST Extend](https://extend.castsoftware.com/)  
The extension comes as a Nupkg.

## Step 2 : Extract the extension from the Nupkg 
The Nupkg acts like a basic archive. It wrapped the extension's materials. It can be unzipped with any archive manager like 7Zip, etc.
Once the archive is extracted, you should now see two files :  
* The Demeter extension for Neo4j as a JAR file
* A zip named "DemeterConfiguration_timestamp.zip" containing the configuration of the extension ( Do not unzip it, the file will be processed in this format ). The value of "timestamp", in the name of the zip file, is a variable that will change over the time. For example, "DemeterConfiguration_2020_11_23_165729.zip".
* A last zip containing the Daemon _DMDaemon_v1.2.0.exe_ and its properties file

## Step 3 : Install the Neo4j extension 
### _After 2.3.0_

Launch the _Demeter.exe_ installer and select where to install the Demeter Workspace.
Click on continue to install Demeter to the selected directory. You can choose to install it anywhere on your machine as long as you have the administrator access to the folder.

Once the installation finished, go to the directory specified in the installation. 
You should find the different files related to the extension along with a PowerShell Script named "post_install.ps1".

Open a **Administrator** PowerShell prompt in this specific directory and launch the script. ⚠️ The script will not be executed without the administrator access.  
Follow the instructions displayed on the installer, and change the parameters if necessary. 


### _Before 2.3.0_
Take the .jar package named 'demeter-%VERSION%.jar' in the extracted archive. Drag & drop this file in the Neo4j plugin folder ( By default this folder is located in %CAST IMAGING INSTALLATION FOLDER%\neo4j\plugins )

After this operation, you'll have to restart your Neo4J instance. The service to restart is labeled "CAST Imaging System - Neo4j Graph Database"  
  
💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. Add 'demeter.*' in the whitelist.
For more information, please refer to the [official documentation](https://neo4j.com/docs/operations-manual/4.1/security/securing-extensions/)

## Step 4 : Import the Demeter Configuration

#### 💡  After  _version 2.3.0_ this step should be automatically processed by the installer ( Follow the instructions below only if the installation failed, or if there is nos tags loaded). 

Once the extension is installed, the first step will be to import the configuration.  
Open your navigator and type the url of your Neo4j Server ( for a local installation, the server should be under [localhost:7474](http://localhost:7474/) ). A Neo4j web browser console should now be displayed asking you to log into the system. Log into it.  
:warning: If the 'log tile' is not showing up, type `:server connect` to open it. Please refer to your CAST Imaging administrator for more information on this login step and the required credentials.  
After this step, type `CALL demeter.import("C:/Users/Jhon/PATH_TO_CONFIGURATION_ZIP/data/Configuration.zip")`.
If the operation is successful, the configuration is now correctly loaded and ready to be executed.

## Following steps
Please refer to the [How to use the Demeter Extension](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/wiki/Use-the-Demeter-extension) page.
