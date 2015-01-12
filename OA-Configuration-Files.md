When installing and setting up OpenAnnotate, it's important to understand how configuration settings work.

### Spring Properties Files
Spring loads properties files into the system in a specific order to allow overriding.  Properties are loaded in the following order (last wins):

1. defaults.properties (sensible defaults for every property)
1. project-placeholders.properties (project specific properties)
1. override-placeholders.properties (environment specific properties)

Therefore, if you you want to override a default property, you should place the overridden value in the `override-placeholders.properties` file in your overlay (for more information on creating an overlay, see [Creating an OA Overlay](https://github.com/tsgrp/OpenAnnotate/wiki/Creating-an-OA-Overlay)).

## Default Properties
The following are the configurable properties for OpenAnnotate:

#### serviceAccountUsername
This is the service account username to use when logging in using the "stored" endpoint. The stored endpoint allows you to log in using the configured service account and provide a displayName to identify the user you are logging in for. **NOTE: This property must be overridden if you're using the "stored" endpoint.**

Default Value: `""`

#### serviceAccountPassword
This is the service account password to use when logging in using the "stored" endpoint. The stored endpoint allows you to log in using the configured service account and provide a displayName to identify the user you are logging in for. **NOTE: This property must be overridden if you're using the "stored" endpoint.**

Default Value: `""`

#### isServiceAccountPasswordEncrypted
True if the password for the service account for the stored login endpoint is encrypted, false otherwise.

Default Value: `false`

#### oaUrl
This URL points to the running instance of OpenAnnotate. It is used to locate proper resources such as CSS and JS files.

Default Value: `http://localhost:8080/OpenAnnotate`

#### emailInviteUrl
This URL is the URL to use in the invitation to collaborate email. If the `[docId]` placeholder is specified, it will be replaced by the `objectId` of the document being viewed when the invitation is sent.

Default Value: `http://localhost:8080/OpenAnnotate/viewer.htm?docId=[docId]&presenterMode=true&readOnlyView=false`

#### ocRestEndpointAddress
This URL is the REST endpoint for the running instance of OpenContent. If OpenAnnotate is being used in a load balancing setup and the instances of OpenAnnotate and OpenContent are on the same server, this property ensures that the requests to OpenContent are always directed to the same OpenContent instance.

Default Value: `http://localhost:8080/OpenContent/rest`

#### clientRequestUrl
The URL that client requests from OpenAnnotate to OpenContent should be made to. This property is useful in a load balancing situation where client requests can go to any instance of OpenContent but internal OpenAnnotate requests need to go to the same OpenContent instance - this property is intended to be used with the `ocRestEndpointAddress` property.

Default Value: `http://localhost:8080/OpenContent/rest`

#### collaborationEndpoint
This URL is the endpoint on which the web socket server is listening for a connection. This should be used when OpenAnnotate is being run in collaboration mode. If collaboration mode is enabled but this property is not specified, collaboration mode will not work properly.

Default Value: `http://localhost:3000`

#### collaborationModeEnabled
This property represents whether or not OpenAnnotate is being run in collaboration mode to take advantage of features like real-time annotations and chat functionality.

Default Value: `false`

#### helpUrl
This URL points to a "help" website for using OpenAnnotate. **This is not recommended to be overriden.**

Default Value: `http://www.tsgrp.com/multimedia/TsgLearningZone/TsgLearningZone.html?itemName=OpenAnnotate&demoId=0`

#### printSummaryBaseType
This is the base type to use when fetching the attributes for the print summary window. If the attributes specified are not attributes on this type, OpenAnnotate will fail to initialize properly.

Default Value: `Document`

#### oaLogoPath
The path for the logo to display at the top left corner on the toolbar in the OpenAnnotate interface. Useful to override for different client logos. This path is relative to the `src/main/webapp` directory.

Default Value: `images/logo.png`

#### documentResolution
This is the resolution to use when transforming PDFs into PNGs for display in OpenAnnotate.

Default Value: `244`

#### pageZoom
The initial page zoom to use when loading a document. The allowed values are either `fitHeight` or `fitWidth`. Fit height will adjust the document so the entire height is visible (best suited for PDFs and other text documents). Fit width will adjust the document so the entire width is visible (best suited for images).

Default Value: `fitWidth`

#### numPreloadPages
The number of pages to preload. Preloading works by making requests to fetch pages close to the current page the user is viewing in order to cache the image, which results in shorter load times when the page is changed. The allowed values are the following:

* `0`: This tells OA to preload all the pages of the document
* `-1`: This tells OA to not use preloading at all
* Any other positive integer: This integer specifies the total number of pages to preload, half will be pages forward from the current page and the other half will be behind the current page. **The configured value should therefore be a multiple of 2. Because the number of pages to preload is divided in half, specifying `1` and `2` accomplishes the same thing.** Once the number of preloaded pages equals the configured value, no more pages will be preloaded until the page is changed.

Default Value: `10`

#### enhancedColorMode
This flag controls the colors that are displayed and allowed to be chosen for annotations. If set to `true` there is no limit on the color of created annotations and the downloaded annotations will maintain their colors. If set to `false` the user may not choose different colors for annotations and instead, all of the user's annotations will be red (or yellow if it's a highlight) and all other annotations will be blue (the same is true for the downloaded annotated PDF).

Default Value: `true`

#### dateFormat
The format to use when displaying dates in annotation dialog boxes. The formatting uses the Open Source library Moment.js, so any formats found on the Moment.js [formatting docs](http://momentjs.com/docs/#/displaying/format/) may be used.

Default Value: `MM/DD/YYYY`

#### viewAnnotationSummaryEntries
This is the number of entries to default to showing when the annotation summary pane is opened. The allowed values are:

* `10`
* `25`
* `50`
* `100`

Default Value: `100`

#### enabledButtons
This is the list of buttons that are enabled and will therefore appear on the OpenAnnotate toolbar for user interaction. To remove a button from the toolbar, remove it from the list of buttons in this property. The default is that all buttons are enabled.

Default Value:

    prevPage,pageEntry,nextPage,zoomOut,zoomEntry,zoomIn,fitWidth,fitHeight,save,undo,redo,refresh,viewSummary,printSummary,annotatedPDF,toggleAnnotations,mouse,stickyNote,drawLine,drawArrow,drawEllipse,drawRect,highlight,strikeout,insertText,help

#### unsavedModificationsWarningMessage
This is the message that appears to the user when they attempt to refresh or close the OpenAnnotate window while they have modifications to their annotations that have not yet been saved to the server.

Default Value: `You have unsaved annotations. Click the 'Save' button to save your annotations before exiting.`

#### presenterExitWarningMessage
This is the message to display to the presenter if they try to refresh / close the OA window. We want to make sure they really want to refresh / close the window since if they're the presenter they will lose their presenter privileges upon doing so.

Default Value: `WARNING: You are the presenter. If you refresh / close this browser window you will no longer be the presenter.`

#### errorMessages
Many of the OpenAnnotate error messages are configurable as well. The following is a list of configurable error messages:

* `loadPageImageErrorMessage`: Error to show if a page image fails to load
* `loadAnnotationsErrorMessage`: Error to show if annotations fail to load
* `loadObjectInfoErrorMessage`: Error to show if fetching the object's meta-data fails
* `noObjectIdErrorMessage`: Error to show if no objectId is provided
* `ticketNotFoundErrorMessage`: Error to show if an invalid ticket is used
* `saveAnnotationsErrorMessage`: Error to show if saving annotations fails

Each of the above properties takes a string as its value.

#### slideViewerMimetypes
This is a comma separated list of mimetypes that should be viewed using the [slide viewer](https://github.com/tsgrp/OpenAnnotate/wiki/Using-Slide-Viewer-with-OpenAnnotate). If the document being viewed  has a mimetype that is in this list, the slide viewer will be used instead of the default viewer.

Default Value: `image/tiff,image/tiff-aperio,image/jpeg,image/png,image/gif`

#### nonTiledSlideViewerMimetypes
This is a comma separated list of document mimetypes that should use the Slide viewer BUT ARE NOT TILED. **NOTE: This should be a subset of the `slideViewerMimetypes` property.**

Default Value: `image/jpeg,image/png,image/gif`

#### slideViewerTileDirectoryRoot
This is the root directory on the server filesystem where the slide viewer "tiles" should be served from. It is commonly a URL that is redirected through Apache to request files from the server.

Default Value: `http://localhost:8080/OpenAnnotate/images/seadragon/`
