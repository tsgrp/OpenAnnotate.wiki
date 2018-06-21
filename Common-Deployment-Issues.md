While deploying either locally to a client, there's a long list of issues that pop up simply due to environment issues.  This page is meant to be a quick reference guide for many of the those that pop up.  Everything here should be sorted by a telltale error message and offer solutions / causes.  Feel free to add any issues you work through!  And if nothing here solves your issue, be sure to take a look at: https://github.com/tsgrp/HPI/wiki/Development-Troubleshooting-and-Tips  
  
***
## Not Serializable

```
Caused by: java.io.NotSerializableException: com.tsgrp.oa.core.OAContext
```
**Cause(s):** Some of our variables used in OpenAnnotate's middle-layer java can't be written to/from disc, which makes ehcache sad, and whiney.  Hopefully this will go away when OpenAnnotate's middle-layer does, but this entry should remain as memorial for all the times Jon and Marc needed to repeat themselves.
**Solution(s):** None needed. This error is expected, and doesn't cause any actual issues.  Look elsewhere on this page for the true cause of your sorrows.  
  

***

## Unrecognized JSON
   
```
Error Loading Annotations -> ${OA_ROOT}/annotation/all (400 Bad Request)
OR 
Error Loading Document Info -> 'Could not read JSON: Unrecognized field "someFieldName"'
```
**Cause(s):** Both of these indicate a problem with the OC-client JARs that get built into the OA war.  Essentially they are either:
_A._ Out of date with the corresponding JARs being used in OC.
_B._ Compiled with a different version of Java than the corresponding JARs being used in OC.
**Solution(s):** Recompile yo JARs.  Build OC, and grab the following three JARs from the exploded build directory:
`oc-core-client-2.x.jar`
`oc-transformation-client-2.x.jar`
`oc-universal-client-2.x.jar`
Overwrite the jars in {OA_HOME}\libs with the ones you just grabbed.  Grin at Natalia or do a little dance. Rebuild and deploy OA.
  
  
***

## Imagemagick Command Exception

```
Caused by: org.im4java.core.CommandException: org.im4java.core.CommandException: convert.exe: unable to load module `${MAGICK_HOME}\modules\coders\IM_MOD_RL_PNG_.dll': The specified module could not be found.
```
**Cause(s):** Either:
_A._There is an error with the file permissions on the installed ImageMagick folder.  If the permissions on that folder restrict the running tomcat from running IM commands you could see thing.
_B._ The ImageMagick directory is not present on the system's path variable.  While one of OpenAnnotate's great forefathers once thought this wasn't necessary, because we specify ${MAGICK_HOME}, it turns out IT IS.  This is because ImageMagick can't properly delegate to Ghostscript when running commands from distant folders if its not on the path.  Who knew!
**Solution(s):** 
_A._ Check that the ImageMagick directory and its files are not Read-Only and that the user account which will be running the OpenAnnotate Server.
_B._ Add the same directory specified by ${MAGICK_HOME} to the beginning for the `path` environment variable.


***

## OA loads login page, but 404's when trying to actually login

```
I/O error on POST request for "http://localhost/alfresco/OpenContent/authentication/validateSession?ticket=...." connection refused: connect; nested exception is java.net.ConnectException: Connection refused: connect
```
**Cause(s):** Either:
_A._ There is an error due to cross-domain issues with OA trying to hit "http://localhost/alfresco/OpenContent/.." notice there is no port number after localhost. This is due to an improperly configured overlay file.
**Solution(s):** 
_A._ Go to your `override-placeholders.properties` file in `C:\OpenAnnotate\code\overlay\COMPUTER_NAME\WEB-INF\classes` and change both `ocRestEndpointAddress=http://localhost:8080/alfresco/OpenContent` and `clientRequestUrl=http://localhost:8080/alfresco/OpenContent` to include the proper port number.


***