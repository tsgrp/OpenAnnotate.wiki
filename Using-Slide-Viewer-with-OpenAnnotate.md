OpenAnnotate includes support for viewing images using the slide viewer. The slide viewer uses the [OpenSeadragon viewing library](https://openseadragon.github.io/).

## OpenSeadragon
The OpenSeadragon viewing library works by serving many "tiles" to the browser instead of one large image, similar to Google Maps. The library requests different "tiles" depending on the current zoom of the user and what point on the image the user is currently viewing. The "tiles" are generated using a [command line tool](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS), in particular, the `dzsave` command. An example of generating the tiles can be found [here](http://libvips.blogspot.com/2013/03/making-deepzoom-zoomify-and-google-maps.html).


### Serving Tiles

Generating your pyramidal tile structure should result in two pieces- a .dzi file for OpenSeadragon to read, and the  image's tiles in a _tiles directory. These should be served from Apache as an HTTP Directory, so OpenSeadragon can access the tiles via URL.

Relative paths are important- if you're serving a DZI at `http://localhost/slides/test/test.dzi`, then your tile directory should sit next to it- at `http://localhost/slides/test/test_files`.


## Configuring OpenAnnotate to Use Slide Viewer
In order to utilize the slide viewer features, you must configure OpenAnnotate and OpenContent to support it. Specifically, you must list the supported mimetypes for slide viewer in both OpenAnnotate and OpenContent. And you must tell OpenAnnotate where the root directory is with the pre-generated "tiles".

### OpenAnnotate Properties
The two properties that must be set in OpenAnnotate are the `slideViewerMimetypes` and `slideViewerTileDirectoryRoot` properties. For more information on these properties and how to set these properties, read [OA Configuration Files](https://github.com/tsgrp/OpenAnnotate/wiki/OA-Configuration-Files).

### OpenContent Properties
The one property that must be set in OpenContent is the `annotation.slideViewerMimetypes` properties. For more information on how to properly edit a property, see [OC-Configuration-Files](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files).

#### annotation.slideViewerMimetypes
This property tells OpenContent which mimetypes should be treated as slide viewer mimetypes. We need this so that when the document content is requested when OpenAnnotate requests the document information, we don't stream the content if the mimetype is in this list. This should be a comma separated list of mimetype values.

Default Value: `image/tiff,image/tiff-aperio`