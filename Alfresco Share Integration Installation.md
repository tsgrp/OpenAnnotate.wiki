# Installing the OpenAnnotate Share Amp

The oa-share.amp and oa-alfresco.amp packages are designed to create an Alfresco Share customization that allow the user to open an asset in OpenAnnotate directly from the Share application. Here are the steps to install the amp:

1.  Get the oa-alfresco.amp files and copy to ${alfresco.home}/amps folder.

1.  Get the oa-share.amp file and copy to ${alfresco.home}/amps_share folder.

1.  Edit the following files in the oa-share.amp by extracting it or by editing it directly inside the amp:
    - /web/compontent/documentlibrary/annotation-urls.js
    - /web/compontent/documentlibrary/annotation-urls-min.js
    
    These files will need to be updated with the URL of the server that OpenAnnotate is going to be deployed on. In many cases, OpenAnnotate is installed on the same server as Share, but the URL just needs to be configured to wherever the OpenAnnotate.war application is going to be deployed.
            - ex: Alfresco.constants.ANNOTATION_URL = "http://jarvis2:8080/OpenAnnotate/login/external.htm";

1.  If Alfresco and Share are still running, shut them down

1.  Using alfresco.mmt, install the oa-share-amp.amp into the share.war and the oa-alfresco.amp into the alfresco.war by running the following commands:
    ```
    java -jar bin/alfresco-mmt.jar install amps/oa-alfresco.amp tomcat/webapps/alfresco.war -verbose
    java -jar bin/alfresco-mmt.jar install amps_share/oa-share.amp tomcat/webapps/share.war -verbose
    ```

1.  Start up the Alfresco and Share server(s)

1.  To verify the customizations have been installed correctly, open an asset in Share and look at the Document Actions panel on the right-hand side of the screen. Ensure that the asset has a PDF rendition or a suitable image rendition available for OpenAnnotate. The OpenAnnotate action should be available.
