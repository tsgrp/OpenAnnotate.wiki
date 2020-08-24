The OpenAnnotate Alfresco and Share AMPs contain customizations that allow users to open a repository asset in OpenAnnotate directly from the Share web application and/or view assets through the OpenAnnotate viewer directly in the Share interface. This page contains instructions on building the OpenAnnotate Alfresco and Share AMPs from the SVN source code. Once the AMPs are built, follow the [Alfresco Share Integration Installation](https://github.com/tsgrp/OpenAnnotate/wiki/Alfresco-Share-Integration-Installation) instructions for details on deploying the AMPs.

## Building the OpenAnnotate Alfresco AMP

**NOTE:** There are currently no environment specific code updates that are required so no overlay folders need to be created.

1. Pull down the Share AMP source code into a local directory (we'll call this `OA_ALFRESCO_ROOT`) from the following SVN location:

    http://svn.tsgrp.com/repos/annotationtool/trunk/external-integrations/alfresco-share/alfresco-amp

1. Open a command prompt in the `OA_ALFRESCO_ROOT` directory.

1. Run the following command:

        gradle clean amp

1. Navigate to `OA_ALFRESCO_ROOT/build/distributions` to find the built `oa-alfresco.amp` file. 

## Building the OpenAnnotate Share AMP - External Launcher
### This amp provides users an action that will open the document currently being viewed in Share in OpenAnnotate within a new tab

1.  Pull down the Share AMP source code into a local directory (we'll call this `OA_SHARE_EXTERNAL_LAUNCHER_ROOT`) from the following SVN location:

    http://svn.tsgrp.com/repos/annotationtool/trunk/external-integrations/alfresco-share/share-external-launcher-amp

1.  Open the `OA_SHARE_EXTERNAL_LAUNCHER_ROOT/overlay` folder and make a copy of the `overlayExample` directory. Rename this copied folder based on the environment you are creating the amp for (your machine, a development environment, etc.).

1.  In the newly created folder, navigate to `web/components/documentLibrary` and open the `annotation-url.js` file. 

1. Update the `Alfresco.constants.EXTERNAL_LAUNCHER_ANNOTATION_URL` variable to point to the location of the external login endpoint for OpenAnnotate. For example:

        Alfresco.constants.EXTERNAL_LAUNCHER_ANNOTATION_URL= "http://localhost:8080/OpenAnnotate/login/external.htm";

1. Return to the `OA_SHARE_EXTERNAL_LAUNCHER_ROOT` directory and open a command prompt.

1. Run the following command (replace {ENV} with the new overlay directory you created in the `overlay` directory):

        gradle clean amp -Poverlay={ENV}

**Note: You do not need to use an overlay. If you build without an overlay the relative paths will be used and you can create this amp in an environment agnostic way. **

1. Navigate to `OA_SHARE_EXTERNAL_LAUNCHER_ROOT/build/distributions` to find the built `oa-share-external-launcher.amp` file.


## Building the OpenAnnotate Share WebPreview AMP
### This amp allows users to view specific document types within OpenAnnotate, directly in the Share web interface

1.  Pull down the Share AMP source code into a local directory (we'll call this `OA_SHARE_WEBPREVIEW_ROOT`) from the following SVN location:

    http://svn.tsgrp.com/repos/annotationtool/trunk/external-integrations/alfresco-share/share-webpreview-amp

1.  Open the `OA_SHARE_WEBPREVIEW_ROOT/overlay` folder and make a copy of the `overlayExample` directory. Rename this copied folder based on the environment you are creating the amp for (your machine, a development environment, etc.).

1.  In the newly created folder, navigate to `web/components/preview` and open the `annotation-url.js` file. 

1. Update the `Alfresco.constants.WEBPREVIEW_ANNOTATION_URL` variable to point to the location of the external login endpoint for OpenAnnotate. For example:

        Alfresco.constants.WEBPREVIEW_ANNOTATION_URL= "http://localhost:8080/OpenAnnotate/login/external.htm";

1. Return to the `OA_SHARE_WEBPREVIEW_ROOT` directory and open a command prompt.

1. Run the following command (replace {ENV} with the new overlay directory you created in the `overlay` directory):

        gradle clean amp -Poverlay={ENV}

**Note: You do not need to use an overlay. If you build without an overlay the relative paths will be used and you can create this amp in an environment agnostic way. **

1. Navigate to `OA_SHARE_WEBPREVIEW_ROOT/build/distributions` to find the built `oa-share-webpreview.amp` file.
