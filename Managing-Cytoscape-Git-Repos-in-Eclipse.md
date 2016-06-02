This is assuming you have already cloned the repositories and can get a successful build on the command line using maven.
* Download latest version of eclipse, probably “eclipse for java developers”, from eclipse.org/downloads.
* Unpack the archive and run eclipse.
* Go to the git perspective.
* In the Git Repositories view select “Add an existing local git repository”.
* In the Directory field enter /your/path/to/git/cytoscape/cytoscape, then click the Search field. (you may need to check the “look for nested repositories” checkbox”).
* Select all the cytoscape repositories and click Finish.
* Before you can import the projects into eclipse you need to install the maven-git bridge plugin.
* Go to File > Import…
* Select Maven > Check out Maven projects from SCM”
* In the dialog click the link that says “Find more SCM connectors in the m2e marketplace”
* Find and install “m2e-egit”.
* Restart eclipse
* No go back to the git perspective.
* We’ll start by importing the API projects.
* Expand the “api” repository
* Right click on the Working Tree node
* Select “Import Maven Projects”
* Select all the projects and click finish.
* If you go to the Package Explorer in the Java perspective you should see all the projects, and there shouldn’t be any compile errors.
* However, the maven importer sets up the projects as maven projects, but does not set them up properly as git projects.
* Delete all the projects you just imported (no I’m not joking) (no don’t delete contents on disk).
* Now go back to the git perspective and right click on the Working Tree node in the api repository again. This time select “Import Projects”
* Select “import existing eclipse projects” and click next.
* Select all the projects and click Finish.
* Back in the project explorer you should now have perfectly functional Java/Maven/Git projects.
* Repeat the process for the impl repository, and maybe also the app repository, you probably don’t need the other ones.
* Everything should work fine, content assist, debugging, etc…
* If you are curious why the “double import”… As far as I can tell the m2e-egit importer does not actually set up the git connection properly. But when you import the projects the first time it has the side effect of creating the .project files. After deleting the projects you can import them again as regular eclipse projects because the .project files are there. The normal importer appears to set things up correctly.
* Some Extras:
* The app repository has some extra quirks because it uses submodules. Expand the “Submodules” node and make sure each core app is on the master branch. If not right click on each one and select checkout and then select the master branch. You can then import them using the above process.
* Sometimes you get double-hits when doing a file search. If this becomes annoying you can delete (or just close) the xxx-parent projects. In fact you don’t really need anything that doesn’t end in -api or -impl.
* To check out code from git select all the cytoscape repositories, right click and select Pull. There’s an extra step to check out code for core-apps, expand the Submodules node and select all the core apps, then right click and select Pull.
* The “Git Staging” view is where you will do most of your work with git.
* Egit is pretty complicated, I’ll leave it up to you to figure it out, if you have any egit specific questions feel free to ask.
