# Launch and Debug your App using Intellij

### Overview

This page describes:
 * How to launch Cytoscape with your App from inside Intellij.
 * How to debug your app using the Intellij debugger.

<!-- 
Here is an alternative to this method: 
https://github.com/cytoscape/cytoscape/wiki/Launching-Cytoscape-from-Eclipse 
-->

### Launching Cytoscape in Debug mode 

Cytoscape can be started in 'debug' mode.
When started in this manner the UI is not immediately started.
Rather it prints the default debug port number and waits for a connection.

#### From the command line
* In Windows:
```powershell
cytoscape.sh debug
```


* In Linux/Mac:
```bash
cytoscape.sh debug
```

The following shows an example of this run from the `cytoscape/cytoscape` directory.
(As when cytoscape is built from [its git repository](https://github.com/cytoscape/cytoscape).)
```text
$ ./gui-distribution/assembly/target/cytoscape/cytoscape.sh debug
Listening for transport dt_socket at address: 12345
...
```

#### From the Intellij IDE

<!--
 * Click on the little arrow next to the **External Tools** toolbar button and select **External Tools Configurations...** from the dropdown menu. 

 * In the dialog double click on **Program** on the left. This will create a new launch configuration.
 * Change the name to **cytoscape.sh** (or **cytoscape.bat** if you are on Windows).
 * Under **Location** click the **Browse file system...** button.
 * Navigate to the location of your Cytoscape installation.
 * Select the **cytoscape.sh** file (or **cytoscape.bat** if you are on Windows).
 * Click **Apply** then click **Run**.

Cytoscape should launch and you should see the console output in the **Console View**.
Any time you want to launch Cytoscape click on the **External Tools** toolbar button.
-->

### Debugging your App

After launching Cytoscape in debug mode you are ready to connect your IDE to it.
In order for Cytoscape to find your App, your App's jar file will need to be in the
Cytoscape Configuration directory.

#### Preparing your App

* In Linux/Mac

The easiest way to do this is by providing a symbolic link.
```bash
pushd ~/CytoscapeConfiguration/3/apps/installed
ln -s <the git repository of your App>/target/<your App>.jar
```

#### Connecting to Cytoscape with the Intellij Debugger

<!--

 * Click on the little arrow next to the **Debug** toolbar button and select **Debug Configurations...**.
 * Double click **Remote Java Application**.
 * Change the name to **cytoscape**.
 * Under **Port** enter **12345**.
 * Click **Debug**.
 * Switch to the debug perspective, go to the main menu and select **Window > Open Perspective > Other > Debug**. You should see Cytoscape running in the debug view.
-->

### The Intellij Debugger

<!--
Here is a nice tutorial on how to use the Eclipse debugger: [Java Debugging with Eclipse](http://www.vogella.com/tutorials/EclipseDebugging/article.html).

The Eclipse Java debugger supports a very nice feature called Hotswap. 
The debugger allows you to make changes to your code, compile them and run them without leaving the debugger or needing to restart Cytoscape. 
Simply edit some code and save the file and the new code should replace the old code in the debug session. Keep in mind that this only works with edits that do not change top level declarations. 
For example if you add a parameter to a public method or add a field to a class then the debugger will inform you that it cannot replace the old code. When this happens you will have start a new debug session.
-->