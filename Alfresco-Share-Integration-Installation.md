This page contains instructions for installing the OpenAnnotate Alfresco and Share AMPs. This assumes that you have the following two AMP files already packaged:

1. `oa-share.amp`
1. `oa-alfresco.amp`

If you are a developer looking to build these AMP packages from the SVN source code, see the page [Building the OpenAnnotate Alfresco and Share AMPs](https://github.com/tsgrp/OpenAnnotate/wiki/Building-the-OpenAnnotate-Alfresco-and-Share-AMPs).

The `oa-share.amp` and `oa-alfresco.amp` packages are designed to create an Alfresco Share customization that allow the user to open a repository asset in OpenAnnotate directly from the Share web application.

## Installing the OpenAnnotate Alfresco and Share AMPs

1. Copy the `oa-alfresco.amp` file to your `ALFRESCO_HOME/amps` folder.

1. Copy the `oa-share.amp` file to your `ALFRESCO_HOME/amps_share` folder.

1. If you built the OpenAnnotate Share AMP package yourself, you may skip this step. Otherwise, edit the following files in the `oa-share.amp` by extracting it or by editing it directly inside the amp:

    - `/web/compontent/documentlibrary/annotation-urls.js`
    - `/web/compontent/documentlibrary/annotation-urls-min.js`

    You need to update the `Alfresco.constants.ANNOTATION_URL` variable within these files. This variable needs to be updated with the URL of the server that OpenAnnotate is going to be deployed on (even if OpenAnnotate is deployed on the same server as the Share web application).

    For example:

        Alfresco.constants.ANNOTATION_URL = "http://jarvis2:8080/OpenAnnotate/login/external.htm";

1. If Alfresco and Share are running, shut them down.

1. Using `alfresco.mmt`, install the `oa-alfresco.amp` file into the `alfresco.war` file and the `oa-share.amp` file into the `share.war` file by navigating to the ${alfresco.home} directory and running the following commands:

        java -jar bin/alfresco-mmt.jar install amps/oa-alfresco.amp tomcat/webapps/alfresco.war -verbose
        java -jar bin/alfresco-mmt.jar install amps_share/oa-share.amp tomcat/webapps/share.war -verbose

1. Remove the old alfresco and share folders located in the ${alfresco.home}/tomcat/webapps directory.

1. Start up the Alfresco and Share server(s).

1. To verify the AMPs have been installed correctly, open an asset in Share and look at the Document Actions panel on the right-hand side of the screen. Ensure that the asset has a PDF rendition or a suitable image rendition available for OpenAnnotate. The "OpenAnnotate" action should be available.
