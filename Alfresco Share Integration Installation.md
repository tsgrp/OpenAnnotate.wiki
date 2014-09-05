# Installing the OpenAnnotate Share Amp

The OpenAnnotateShare.amp Package is designed to create an Alfresco Share customization that allow the user to open an asset in OpenAnnotate directly from the Share application. Here are the steps to install the amp:

1.  Get the OpenAnnotateShare.amp for your specific environment

2.  If Share is still running, shut it down. Delete the Share webapp folder in _tomcat/webapps_

3.  Using alfresco.mmt, install the amp into the Share.WAR (Note: if you have installed the OpenAnnotateShare AMP into the WAR previously, you may need to install it into a clean Share.WAR file. Install any other Share customization AMPs into the new WAR file) 

4.  Start up the Share server. The files in the WAR file will automatically be copied into a new Share webapp directory, including the OpenAnnotateShare customizations.

5.  To verify the customizations have been installed correctly, open an asset in Share and look at the Document Actions panel on the right-hand side of the screen. The OpenAnnotate action should be available. (If it is not, the share-config-OA file is not being recognized by Share.) Click the OpenAnnotate action to open the asset in OpenAnnotate. (If the OpenAnnotate does not open properly, verify that OpenAnnotate is running and that the URL in the new window is correct)    
