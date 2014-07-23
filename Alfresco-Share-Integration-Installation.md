# Building and Installing the OpenAnnotate Share Amp

The shareOAConfig amp is designed to create share customizations that allow the user to open an asset OpenAnnotate directly from the share application. Here are the steps to create the shareOAConfig for your specific environment:

1.  Open the _src_ folder and make a copy of _overlayExample_. Rename this folder based on the environment you are creating the amp for (your machine, Development environment, etc)

2.  In the newly created folder, navigate to _components/documentLibrary_ and open _annotation-url.js_. Change the hostname URL to the location of OpenAnnotate.

3.  Return to the base shareOAConfig folder and open a command prompt (type "cmd" into the address bar of the file browser). Run the following command: _gradle amp -Poverlay={ENV}_ , where {env} is replaced with the folder your created in the _src_ folder.

4.  Navigate to _build/distributions_ to find the shareOA.amp file

5.  Use the alfresco.mmt installer to install the amp into the Share.WAR file