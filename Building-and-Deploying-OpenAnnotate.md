This guide overviews how to build OpenAnnotate from source into an `OpenAnnotate.war` archive that can be deployed on an application server.

## Source
**Pull down OpenAnnotate from SVN:**
* Repo: http://svn.tsgrp.com/repos/annotationtool/trunk/code  - can be placed in `C:\Projects\OA\trunk\SourceCode` for instance. This will make your `SourceCode` directory contain the OpenAnnotate source.

**Required resources:** Java JDK (min version 1.6), Apache Tomcat 6.x, Gradle 1.8+

## Configure Your Build Environment
To configure your build environment, follow these steps:

1. Create a build properties for your machine in the format: `build-<COMPUTERNAME>.properties` (more details below).
1. Create a setenv for your machine in the format: `setenv-<COMPUTERNAME>.bat` (more details below). This file is not needed if you have the environment variables configured elsewhere. The following must be on your PATH:
    * JAVA_HOME - **NOTE: Make sure to build OpenAnnotate using Java 6 as we still have clients using Java 6!**
    * GRADLE_HOME
1. Create an overlay folder for your machine (or project) in the `overlay` directory. For more information on creating your overlay, see [Creating an OA Overlay](https://github.com/tsgrp/OpenAnnotate/wiki/Creating-an-OA-Overlay).

### Build Properties
Write your own `build-{COMPUTERNAME}.properties` and `setenv-{COMPUTERNAME}.bat` files using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE, WOLFRAM). The only required property is the `overlay` property.  Set this value to the overlay you would like to use during the build. If you do not define an overlay, you must do so at build time with an `-Poverlay` switch in the gradle build command.

You can also define a `deployDir` here which is an absolute path to your application server where OpenAnnotate should be deployed (for example, `deployDir=C:/servers/apache-tomcat-6.0.37-myServer/webapps`). This will tell the build to deploy the built `OpenAnnotate.war` file to the specified location.

### Environment Variables
You must have environment variables set properly for the OA build to work. Here are the important properties to set (can ignore if these are on your PATH already):

* JAVA_HOME
* GRADLE_HOME

**Be sure that your Java version is 1.6x since many of our clients still use Java 6.**

## Client Libraries
OpenAnnotate relies on the following OpenContent client libraries:

* oc-core-client-2.3.jar
* oc-transformation-client-2.3.jar
* oc-universal-client-2.3.jar

**Be sure to update these client JARs if changes have been made to the corresponding OpenContent files before building OpenAnnotate. Again, when these client JARs are built, they must be built using Java 6.** For information on where these JARs should be placed, see the [OpenAnnotate Source Folder Structure](https://github.com/tsgrp/OpenAnnotate/wiki/OpenAnnotate-Source-Folder-Structure) article.

## Building OpenAnnotate
To build OpenAnnotate, open a command prompt in the OA source code folder (where the `build.gradle` file and your specific computer properties files reside), and type the following command:

    gradle clean war deploy

This will build OpenAnnotate and deploy the built war file to the location specified in the `deployDir` property. If you do not wish to deploy the OA war, you can type the following command:

    gradle clean war

This will build OpenAnnotate and you can find the war file in the `OA_HOME/build/libs` directory.
