In order to display pages in the browser, OpenAnnotate rasterizes PDFs into PNGs on-demand. Rasterization processes are CPU-intensive, and some larger installations of OpenAnnotate saw performance declines as they scaled. The external OpenAnnotate Transformation tool allows OpenAnnotate installations to scale the service of these requests horizontally by providing a specialized transformation application that handles rasterization requests on separate compute instances.

See the below graphic for how OpenAnnotate Transformations can be added to an OA installation.

![OpenAnnotate Transformer Architecture Diagram](https://github.com/tsgrp/OpenAnnotate/blob/master/wiki-images/OpenAnnotateTransformer%20Architecture%20Diagram.png?raw=true)