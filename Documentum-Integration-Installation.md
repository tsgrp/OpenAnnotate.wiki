## Install on Webtop/FirstDoc
1. Grab the distribution of the OpenAnnotate Webtop/FirstDoc Customizations.
1. Stop the App Server instance running Webtop/FirstDoc.
1. Copy the OpenAnnotate customizations to your Webtop/FirstDoc directory.
1. Edit/save `/openannotate/app.xml` and update the module being extended to be the existing top level module that is being customized:
    ```xml
    <application extends="custom/app.xml">
    ``` 
    * wdk
    * webcomponent
    * webtop
    * custom
    * openannotate

1. Edit/save `/WEB-INF/web.xml` and update the `AppFolderName` context-param with a value of `openannotate`

    ```xml
    <context-param>
        <param-name>AppFolderName</param-name>
        <param-value>openannotate</param-value>
    </context-param>
    ```
1. Edit/save the `/openannotate/config/library/annotate/annotate_component.xml` file and update the URLs in the following sections to point to your OpenAnnotate/OpenContent instance (do NOT use localhost as the server name):

    ```xml
    <openAnnotateServer>http://servername:8080/OpenAnnotate</openAnnotateServer>
    ```
1. Edit/save the `/openannotate/config/library/annotate/exportAnnotatedPDF_component.xml` file and update the URL in the following section to point to your OpenContent instance:

    ```xml
    <openContentServer>http://servername:8080/OpenAnnotate</openContentServer>
    ```
1. Edit/save the `/openannotate/config/library/annotate/importAnnotatedPDF_component.xml` file and update the URL in the following section to point to your OpenContent instance:

    ```xml
    <openContentServer>http://servername:8080/OpenAnnotate</openContentServer>
    ```

1. Restart your Application Server
1. Right click on any document in your Webtop/FirstDoc instance and choose the new 'Annotate' action to launch OpenAnnotate:
    * User must have 'RELATE' permissions on the document to be able to annotate
    * Document must have a PDF rendition or suitable image rendition

## Install on D2
1. Coming Soon...

## Install on CARA
1. Coming Soon...