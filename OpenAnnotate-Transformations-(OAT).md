In order to display pages in the browser, OpenAnnotate rasterizes PDFs into PNGs on-demand. Rasterization processes are CPU-intensive, and some larger installations of OpenAnnotate saw performance declines as they scaled. The external OpenAnnotate Transformation (OAT, or internally known as Optimus) tool allows OpenAnnotate installations to scale the service of these requests horizontally by providing a specialized transformation application that handles rasterization requests on separate compute instances.

### Related Wiki Pages

[[OAT Architecture Diagram]]

[[OAT Development Guide]]

[[OAT Configuration Guide]]

[[OAT Deployment Guide]]

[[OAT FAQ]]

[[OAT Transformation Engines]]