Before beginning to understand the OpenAnnotate folder structure, be sure to pull down the source code, which is detailed in [Building and Deploying OpenAnnotate](https://github.com/tsgrp/OpenAnnotate/wiki/Building-and-Deploying-OpenAnnotate).

After pulling down the source code, navigate to your local OpenAnnotate source.  The most important folder paths are discussed below:

## /src
The containing source folder for OC.

### /src/main/java
The Java files for OA. These files include controllers, util classes, authentication handlers and configuration files.

### /src/main/webapp
The client side files for OA including Javascript files, CSS, FTL templates, fonts, images, etc.

## /libs
Contains required client JARs from OpenContent. 

**Be sure to update these client JARs when making changes to the source client files in OpenContent.**

## /overlay
Contains overlay folders for different environments, machines and clients. For more information on creating an overlay, see [Creating an OA Overlay](https://github.com/tsgrp/OpenAnnotate/wiki/Creating-an-OA-Overlay).