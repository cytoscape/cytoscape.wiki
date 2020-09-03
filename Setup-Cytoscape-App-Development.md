# Setup for Cytoscape app development

## Overview

Here we'll fork the *Cytoscape samples* repository on GitHub and import it in Eclipse. The *Cytoscape samples* repository contains many example apps that we'll work through later in the ladder. By *forking* the repository, you'll create a copy of the repository for yourself that you can commit to.

## Process

### 1. Fork the repository

Go to [[https://github.com/cytoscape/cytoscape-app-samples]] and click on the *Fork* button. After you've forked your repository, make sure to copy the GitHub repository URL to your clipboard. The URL should be something like `https://github.com/YOU/cytoscape-app-samples`.

### 2. Reveal the GitHub Repository in your IDE

Pick your favorite IDE.

#### Import the GitHub Repository into Eclipse

* Open the **Git** perspective. Go to the main menu and select **Window > Perspective > Open Perspective > Other > Git**.
* In the **Git Repositories** Panel select **Clone a Repository**. The **Clone Git Repository** wizard will open. (Note if you have already cloned the repository then select **Add a Repository** instead.)
* Enter or paste the forked repository URL into the URI field. You may also need to enter your Github login info. Click Next and Finish.
* The **cytoscape-app-samples** repository should now be visible in the **Git Repositories** panel.
* Right-click the **cytoscape-app-samples** repository and select **Import Projects**.
* The **Import** dialog should open and you should see a list of all the sample projects. The **Import As** column should say **Maven** for all the projects. Click **Finish**.
* Open the **Java** perspective. You should see all the sample projects in the **Package Explorer** panel.


#### Open the GitHub Repository with Intellij

* In Intellij, go to the *File* menu and choose *Open*.
* Navigate to the cloned git repository and open it.

Okay! You're all done importing your GitHub repository. You'll see all the sample apps on the left.

