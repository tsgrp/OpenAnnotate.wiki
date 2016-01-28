# OA Client Packaging

Below are the steps that one should follow to package OA for a client.

## Step 1 - Package OA:

- Do an SVN checkout of trunk or whichever version of OA you are going to package for the client.

- Create a UAT branch (if not already created) for the client with the appropriate information/ branch name (ex: bayer-oa, siemens-oa). 

- Once checked out, navigate to the code folder and remove all the build.properties and setenv files that are not your personal files.  Make sure your files have the correct information in them.

- Navigate to the overlay folder and add an overlay for your machine (if it does not already exist) and for the client. The override-placeholders.properties file for the client should not have any of the properties set except for the dateFormat and collaborationModeEnabled.

- Once these are set, build OA. Make sure that your .properties file is pointing to the client's overlay!

- Add the OpenAnnotate.war to your package folder.

## Step 2 - Package OC:
## Step 3:
## Step 4:
## Step 5:
## Step 6:
## Step 7: