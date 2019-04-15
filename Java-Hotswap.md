Java supports and Cytoscape makes use of a very nice feature called Hotswap. 
When the App jar file is generated into the  ~/CytoscapeConfiguration/3/apps/installed/ folder (either by symlink or some other means) Cytoscape will detect that change and update the App.
![Cytoscape update the App](file:///home/fred/Videos/cytoscape_app_autoupdate.gif)
This can be observed by **watching the Cytoscape status bar**. 
You do need to make sure your App can survive being reloaded though. 
You can use the CyActivator.shutDown() method to save data and dispose resources.

The IDE debugger allows you to make changes to your code, compile them and run them without leaving the debugger or needing to restart Cytoscape. 
Keep in mind that this only works with edits that do not change top level declarations. 
For example if you add a parameter to a public method or add a field to a class then the debugger will inform you that it cannot replace the old code. 
When this happens you will have start a new debug session.