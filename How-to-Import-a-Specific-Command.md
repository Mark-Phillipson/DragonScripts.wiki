# Import Commands

These scripts were created using Dragon NaturallySpeaking Professional Individual 15.  Note you will need the Professional Individual version in order to import and edit the scripts.  Please note some of these commands use an SQL Server database which will not be available on your computer, so these script will not work!  Please see [This Link](https://github.com/Mark-Phillipson/DragonScripts/wiki/Getting-Scripts-Working-with-SQL-Server-Database) for information on how to get the scripts working that user database.

![Dragon About](https://github.com/Mark-Phillipson/DragonScripts/blob/master/Images/DragonAbout.png)

Also some of the scripts refer to an external script file and will begin with the following line:
'#Uses"C:\Users\Mark\Documents\ASGF.txt"

[https://github.com/Mark-Phillipson/DragonScripts/blob/master/ASGF.txt](https://github.com/Mark-Phillipson/DragonScripts/blob/master/ASGF.txt)

This file is also available under code and can be downloaded. Wherever you decide to download it, you will also need to edit each script to point to the actual location on your computer. This file contains the general functions that more than one script use along with the database connection strings.

If you wish to import a specific command from the MyCommands.xml file please follow the following steps:

* Click Code to go to the repository, then right click the MyCommand.xml file and select save target as.

* With Dragon NaturallySpeaking open and a profile active issue the command Open Command Browser.

* Then switch to manage mode 

* Then choose import from the task pane

* Then navigate to the file using the File Dialog. Remember to change the file type to XML:

![Import Commands File Dialog](https://github.com/Mark-Phillipson/DragonScripts/blob/master/Images/ImportAdvancedScriptingCommands.png)

* Once you have selected the file you will be asked to check the file against the XML definition. Say yes to this.

* Then you should get the import commands dialog box. Follow the steps in the following screenshot to for example import the Enter Timestamp command:

![Import Commands Dialog](https://github.com/Mark-Phillipson/DragonScripts/blob/master/Images/ImportDragonCommands.png)