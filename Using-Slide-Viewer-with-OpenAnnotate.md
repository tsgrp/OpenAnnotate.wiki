OpenAnnotate includes support for viewing images using the slide viewer. The slide viewer uses the [OpenSeadragon viewing library](https://openseadragon.github.io/).

## OpenSeadragon
The OpenSeadragon viewing library works by serving many "tiles" to the browser using the [Deep Zoom](http://en.wikipedia.org/wiki/Deep_Zoom) specification. This works similarly to Google Maps - instead of serving one gigantic image of the Earth and all its streets, Google Maps will return sections of the map to the user as they are requested. You can think of these sections, or "tiles", as being defined by their latitude and longitude. Most importantly, they are also defined at different levels - the streets shown at the city level are not shown at the country level. Just as Google Maps, OpenSeadragon requests different "tiles" depending on the current zoom of the user and what point on the image the user is currently viewing. 

For our purposes, these "tiles" are generated ahead of time using [VIPS](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS), a command line tool. An example of generating the tiles can be found [here](http://libvips.blogspot.com/2013/03/making-deepzoom-zoomify-and-google-maps.html). Keep in mind that this is not the only way to generate these tiles - there are many possible options for generating these tiles depending on environment and use-case.


### Serving Tiles

Generating your pyramidal tile structure should result in two pieces - a `.dzi` file for OpenSeadragon to read, and the  image's tiles in a `_tiles` directory. These should be served from Apache as an HTTP Directory, so OpenSeadragon can access the tiles via a URL. For some examples of how to point OpenSeadragon to your HTTP Directory, please see the OpenSeadragon DZI page [here.](https://openseadragon.github.io/examples/tilesource-dzi/)

**NOTE:** Relative paths are important. If you're serving a `.dzi` file at `http://localhost/slides/test/test.dzi`, then your tile directory should sit next to it at `http://localhost/slides/test/test_files`.


## Configuring OpenAnnotate to Use Slide Viewer
In order to utilize the slide viewer features, you must configure OpenAnnotate and OpenContent to support it. Specifically, you must list the supported mimetypes for slide viewer in both OpenAnnotate and OpenContent. And you must tell OpenAnnotate where the root directory is with the pre-generated "tiles".

### OpenAnnotate Properties
The two properties that must be set in OpenAnnotate are the `slideViewerMimetypes` and `slideViewerTileDirectoryRoot` properties. For more information on these properties and how to set these properties, read [OA Configuration Files](https://github.com/tsgrp/OpenAnnotate/wiki/OA-Configuration-Files).

### OpenContent Properties
The one property that must be set in OpenContent is the `annotation.slideViewerMimetypes` properties. For more information on how to properly edit a property, see [OC-Configuration-Files](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files).

#### annotation.slideViewerMimetypes
This property tells OpenContent which mimetypes should be treated as slide viewer mimetypes. We need this so that when the document content is requested when OpenAnnotate requests the document information, we don't stream the content if the mimetype is in this list. This should be a comma separated list of mimetype values.

Default Value: `image/tiff,image/tiff-aperio`