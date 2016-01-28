These steps are for building the OpenAnnotate D2 plug-in. There seems to be a sparsity of instruction for doing so on 4.1, so this guide is geared towards building it for 4.1 and above; versions before 4.0 don't require a plug-in.

# Getting the necessary JAR files

Make sure you have the latest **tsgrp.jar** file (typically found within OC Trunk).

Run the **D2-Installer** for your version, directing it to a Tomcat install. Note: You do not need to run the tomcat.

After running the installer, go into your deployed WAR file and grab the lib and classes folders in WEB-INF. These have the files necessary for building D2 plugins. Make note of where you place these folders.

# Setting up the Eclipse Version
In external-integrations, there is a D2/4.1 folder. Set your workspace for the project to **4.1**. Note that you will also have to **Import an existing project** and import tsgrp-OpenAnnotateD2.

At this point you should have approximately 14 build errors.

# Setting up the Classpath
Open your build.properties file and make sure that D2_4x_LIB and D2_4x_CLASSES are set to the above D2 lib and classes folder(you took note of where you deployed these, right?)

For example:
`D2_4x_LIB=C:/Apache/apache-tomcat-7.0.64-D2/webapps/D2/WEB-INF/lib
D2_4x_CLASSES=C:/Apache/apache-tomcat-7.0.64-D2/webapps/D2/WEB-INF/classes
`

Right-click your project, properties, configure build-path, and add External Jar. Here, add your **tsgrp.jar** , and define the above D2_4x_LIB and D2_4x_CLASSES variables, pointing to the above paths.

After this, do a complete clean, and your build errors should be gone!

# Building
After your project has been setup, right-click build.xml (or select from the external tools configuration) "Build from Ant Buildfile". With any luck, you now have a fresh and fancy OpenAnnotateD2.jar in your dist folder!

# Potential Errors
## Problem: failed to create task or type getEclipseClasspath(build.xml:52)
If you get this error, go into your Window -> Preferences -> Ant -> Ant Home Entries, and here, add the entire tools folder in the project.