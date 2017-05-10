# OA Client Packaging

Below are the steps that one should follow to package OA for a client.

### Step 1 - Package OA:

- Do an SVN checkout of trunk or whichever version of OA you are going to package for the client.

- Create a UAT branch (if not already created) for the client with the appropriate information/ branch name (ex: bayer-oa, siemens-oa). 

- Once checked out, navigate to the code folder and remove all the build.properties and setenv files that are not your personal files.  Make sure your files have the correct information in them.

- Navigate to the overlay folder and add an overlay for your machine (if it does not already exist) and for the client. If the client had a previous UAT branch or provided config files (override-placeholders.properties, dfc.properties, etc.) use those in their overlay.  Otherwise, placeholder override-placeholders.properties files for the client should not have any of the properties set except for the dateFormat and collaborationModeEnabled.

- Once these are set, build OA. Make sure that your .properties file is pointing to the client's overlay!

- Add the OpenAnnotate.war to your package folder.

- Commit the files to your branch.

### Step 2 - Package OC:

- Do an SVN checkout of trunk or whichever version of OC you are going to package for the client.

- Create a UAT branch (if not already created) for the client.

- Once checked out, navigate to the projects/clients folder.  Add a folder for this client and remove all the other client folders.

- In the new client folder, add a build.properties file and setenv file for the client.  Make sure that you also have the necessary files for building (build.gradle, settings.gradle, classes, overlay, etc.) so you can build later on.  Use another project file as an example.

- Build OC and add the OpenContent.war/alfresco.war to your package folder.

- Commit the files to your branch.

### Step 3 - ImageMagick, Node.js and GhostScript:

- When we package for clients, we give them the ImageMagick, Node.js, and GhostScript executable files.

- To get the latest GhostScript executable, navigate to: 
http://ghostscript.com/download/

- To get the latest Node.js executable, navigate to: 
https://nodejs.org/en/download/

- To get the ImageMagick executable, navigate to the tsg snap server: 
http://tsgsnapserver/install/ImageMagick/

### Step 4 Socket Server:

- Navigate to the socket-servers/node folder in your checked out OA branch.

- Open a command prompt and type npm install.

- Zip up all the files in this folder into 'socket-server.zip'

- Add this zip file to your package folder.

### Step 5 Webtop/FirstDoc/D2 Customizations:

- https://github.com/tsgrp/OpenAnnotate/wiki/Building-the-OpenAnnotate-D2-Plugin  Ask Zach G. for help if needed!

- Webtop ** Information To Be Added **

- FirstDoc ** Information To Be Added **

### Step 6 IQ-TSG:

- We give clients a detailed document that will help them with setting up OA in their environment.

- Navigate to documentation/controlled in your OA branch and get hte IQ-TSG-OpenAnnotate document.

- Go through the document and make any updates you need for your client (ie, Switch information so it's relevant to WebTop or FirstDoc).

- Save the updates and add it to your package folder. 

### Step 7 Final Packaging:

- Once the steps are completed, go back through your package folder and make sure all of the necessary files are there (also making the assumption you tested both the OA and OC branches for the client).

- Zip up the package folder for the client.