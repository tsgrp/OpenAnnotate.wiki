When installing and setting up OpenAnnotate, it's important to understand how configuration settings work.

### Spring Properties Files
Spring loads properties files into the system in a specific order to allow overriding.  Properties are loaded in the following order (last wins):

1. defaults.properties (sensible defaults for every property)
1. project-placeholders.properties (project specific properties)
1. override-placeholders.properties (environment specific properties)

Therefore, if you you want to override a default property, you should place the overridden value in the `override-placeholders.properties` file in your overlay (for more information on creating an overlay, see [Creating an OA Overlay](https://github.com/tsgrp/OpenAnnotate/wiki/Creating-an-OA-Overlay)).

## Default Properties
The following are the configurable properties for OpenAnnotate:

#### helpUrl
This URL points to a "help" website for using OpenAnnotate. **This is not recommended to be overriden.**

Default Value: `http://www.tsgrp.com/multimedia/TsgLearningZone/TsgLearningZone.html?itemName=OpenAnnotate&demoId=0`

#### endpointAddress
The base OpenContent REST endpoint address. OpenAnnotate proxies calls to OpenContent using the provided REST endpoint address.

Default Value: `http://localhost:8080/OpenContent/rest`

#### oaLogoPath
The path for the logo to display at the top left corner on the toolbar in the OpenAnnotate interface. Useful to override for different client logos. This path is relative to the `src/main/webapp` directory.

Default Value: `images/logo.png`

#### pageZoom
The initial page zoom to use when loading a document. The allowed values are either `fitHeight` or `fitWidth`. Fit height will adjust the document so the entire height is visible (best suited for PDFs and other text documents). Fit width will adjust the document so the entire width is visible (best suited for images).

Default Value: `fitHeight`

#### numPreloadPages
The number of pages to preload. Preloading works by making requests to fetch pages close to the current page the user is viewing in order to cache the image, which results in shorter load times when the page is changed. The allowed values are the following:

* `0`: This tells OA to preload all the pages of the document
* `-1`: This tells OA to not use preloading at all
* Any other positive integer: This integer specifies the total number of pages to preload, half will be pages forward from the current page and the other half will be behind the current page. **The configured value should therefore be a multiple of 2. Because the number of pages to preload is divided in half, specifying `1` and `2` accomplishes the same thing.** Once the number of preloaded pages equals the configured value, no more pages will be preloaded until the page is changed.

Default Value: `10`

#### dateFormat
The format to use when displaying dates in annotation dialog boxes. The formatting uses the Open Source library Moment.js, so any formats found on the Moment.js [formatting docs](http://momentjs.com/docs/#/displaying/format/) may be used.

Default Value: `MM/DD/YYYY`

#### errorMessages
Many of the OpenAnnotate error messages are configurable as well. The following is a list of configurable error messages:

* `loadPageImageErrorMessage`: Error to show if a page image fails to load
* `loadAnnotationsErrorMessage`: Error to show if annotations fail to load
* `loadObjectInfoErrorMessage`: Error to show if fetching the object's meta-data fails
* `noObjectIdErrorMessage`: Error to show if no objectId is provided
* `ticketNotFoundErrorMessage`: Error to show if an invalid ticket is used
* `printAnnotationSummaryErrorMessage`: Error to show if generating the print summary table fails
* `generateAnnotationSummaryErrorMessage`: Error to show if generating the annotation summary table fails
* `deleteAnnotationsErrorMessage`: Error to show if deleting an annotation fails
* `saveAnnotationsErrorMessage`: Error to show if saving annotations fails

Each of the above properties takes a string as its value.
