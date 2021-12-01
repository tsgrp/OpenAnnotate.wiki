Welcome to the Alfresco Enterprise Viewer wiki!  
(Formerly OpenAnnotate)

Alfresco Enterprise Viewer (AEV) provides high-speed and secure viewing of document, video and audio content with team collaborative annotation, redaction and other modern document capabilities for Alfresco Content Services (ACS). It features collaboration and lightweight PDF editing features. While AEV has been productized on Alfresco ACS, it has the unique ability to connect to different repositories through services work product including, but not limited to, Documentum and Hyland Flex (NoSQL).

Alfresco Enterprise Viewer can be utilized as a standalone viewer or can be utilized within applications such as the Alfresco Content Accelerator.

Alfresco Enterprise Viewer is configured out of the box to allow Annotations on documents that have either their native content or a rendition in the following formats:

- PDF
- JPEG
- GIF
- PNG
- MP4
- TIFF (when using the ImageMagick transformer)

If the documents in your repository are already available in one of the above formats, then you are all set to go! If your documents are not available in one of the above formats, it is easy to write a transformer that will render your documents into one of the above formats. The most common example of this is in a Documentum or Alfresco repository to configure all .doc or .docx files to be rendered into a pdf when they are checked into the repository.

The guides below offer details on how to install Alfresco Enterprise Viewer into your repository and details on how to build and develop on top of Alfresco Enterprise Viewer.

## Official Documentation
[[Installation Guide]]

[[Documentum Integration Installation]]

[[Alfresco Integration Installation]]


## Quality Documentation
[[Feature Matrix]]

[[Traceability]]

[Alfresco Enterprise Viewer Issue and Enhancement Management](https://github.com/tsgrp/OpenAnnotate/wiki/OpenAnnotate-Issue-and-Enhancement-Management)

## Core
[Building and Deploying Alfresco Enterprise Viewer](https://github.com/tsgrp/OpenAnnotate/wiki/Building-and-Deploying-OpenAnnotate)

[AEV Configuration Files](https://github.com/tsgrp/OpenAnnotate/wiki/OA-Configuration-Files)

[Creating an AEV Overlay](https://github.com/tsgrp/OpenAnnotate/wiki/Creating-an-OA-Overlay)

[Alfresco Enterprise Viewer Source Folder Structure](https://github.com/tsgrp/OpenAnnotate/wiki/OpenAnnotate-Source-Folder-Structure)

[[High Level Architecture]]

## Features
[Using Alfresco Enterprise Viewer Collaboration Features](https://github.com/tsgrp/OpenAnnotate/wiki/Using-OpenAnnotate-Collaboration-Features)

[Using Slide Viewer with Alfresco Enterprise Viewer](https://github.com/tsgrp/OpenAnnotate/wiki/Using-Slide-Viewer-with-OpenAnnotate)

## External Integrations
[Building the Alfresco Enterprise Viewer Alfresco and Share AMPs](https://github.com/tsgrp/OpenAnnotate/wiki/Building-the-OpenAnnotate-Alfresco-and-Share-AMPs)

## Developers

[[API and Javadoc]]

[Using JRebel With AEV](https://github.com/tsgrp/OpenAnnotate/wiki/Using-JRebel-With-OA)

[Localization](https://github.com/tsgrp/OpenAnnotate/wiki/Localizaton)

[[Integrations]]

[[Creating a Release]]

## FAQ

[[FAQ]]

[Performance Tuning](https://github.com/tsgrp/OpenAnnotate/wiki/Performance-Tuning)

[[Transforming video files with FFMPEG]]

## Release Notes

[[Release Notes]]