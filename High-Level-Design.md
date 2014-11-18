#Technology
OpenAnnotate is a web application built leveraging J2EE technologies and the jQuery javascript library. The following diagram overviews the key OpenAnnotate architecture components:

##High Level Design Diagram

##Process Flow Diagram

The following diagram follows a typical request, showing all of the intermediate communication between the various OpenAnnotate components:

###Process Flow Description

The following describes the process diagram above in more detail.

####Click on "Annotate" Action

When the user chooses the "Annotate" right click menu option from Webtop/FirstDoc, the document is checked to verify that the user has at least "RELATE" permissions on the document, and that the document has a PDF rendition or other supported image rendition. If the above checks return false for either one, the user is displayed an error message with the reason they are unable to annotate. If the checks above pass, the user's credentials are passed to OpenContent to generate a ticket.

#####Initialize OpenAnnotate

The following four AJAX calls are made as soon as a user launches OpenAnnotate. The requests are 'asynchronous', so each call may not necessarily happen in this order:

#####getDocumentInfo

This call passes in the objectId of the document being annotated and returns some basic info to OpenAnnotate including the following:

- Number of pages
- Dimensions of each page
- Resolution of the document
- Document properties (Object Name, Title, etc)

When OpenContent retrieves the PDF from the repository for evaluation, the contents of the PDF is cached into a local ehCache repository in memory. When any future call by any user attempts to get this same objectId, the ehCache repository is used to enhance performance and prevent unnecessary strain on the Documentum Content Server. The cache is keyed by the objectId and the lastModifyDate of the document in Documentum to ensure that users never see outdated content.

#####getPage

This call passes in the objectId of the document being annotated as well as a page number. It will return a PNG image for the corresponding document/page requested. The PDF content is retrieved from the cache as described above to prevent unnecessary strain on the content server. The PDF is then passed to the ImageMagick transformation engine for processing of the PDF into an image. The result of the pdf to image transformation is cached in the ehCache so that subsequent users do not have to wait for the same transformation to be performed.

The getPage call is initially called for the page currently being viewed, but to increase performance, a separate AJAX call is made after the initial page is loaded to preload the pages before and after the current page so that the images are already present on the client machine for fast page changes. The amount of pages that are preloaded is configurable.

If the user is running Internet Explorer 8, an additional transformation is necessary to perform because of a limitation of the down-sample quality in IE8. When IE8 down-samples images, the quality of the image becomes increasingly difficult to read as the user zooms out. To correct this issue in IE8, a separate transformation is performed for users that are running IE8. When a getPage request is sent from IE8, the user's current zoom level and window size is added to the request to allow a secondary transformation to be performed on the server to ensure that the png image that is returned exactly matches the users window size. This avoids the IE8 issue of not properly down-sampling images. The second request is performed asynchronously, so that a user does not have to wait for the second transformation request to be completed before being able to view the content. The result of this is a seamless experience for IE8 users that will see the image quality improve as the specific resolution image is transformed and returned.

#####getText

This call passes in the objectId of the document as well as a page number. The purpose of this call is to allow OpenAnnotate to perform "highlight" or "strikethrough" operations on sections of the png image that contain text. It will return json that represents the following:

- The rectangle coordinates of each line of text
- A section identifier for each coordinate set that orders the individual text sections for proper highlighting/strikethrough behavior

The process of computing the rectangle coordinates and section ordering utilizes the iText library. Using iText allows for the individual text to be extracted from the PDF of document as well as determine the x,y coordinates of each line. This extraction process allows OpenAnnotate to mimic the 'selection' of text since coordinates of the individual characters can be determined and combined into text sections.

As with the getPage call, the getText call initially only loads the text location information for the current page, but the text location is preloaded for the pages before and after the current page to increase performance.

#####getAnnotations

This call passes in the objectId of the document and will query the Documentum repository for the related "dm\_note" objects that contain each user's individual annotations for the document. Each user's annotations are stored in their own separate dm\_note object in the repository to allow for multiple users to be annotating the document concurrently. The call will return json that represents all annotations that have been made on this document.

The getAnnotations call is made once at the initialization of the application and will load all annotations across all pages of the document. This is to allow the summary page to function correctly showing all annotations across the entire document.

##Web Browser

A Web Browser is required for a user to access OpenAnnotate. OpenAnnotate currently supports Internet Explorer 8+, Firefox, Safari & Chrome.

##Web Application Server

Any J2EE servlet container can run OpenAnnotate. OpenAnnotate has been tested/validated on the Apache Tomcat application server.

###J2EE

OpenAnnotate uses J2EE technology for all of its server-side processing. This includes, J2SE, Servlet, JAXP, FreeMarker, as well as DOM.

Reference: [http://java.sun.com/javaee/](http://java.sun.com/javaee/)

###FreeMarker Template (FTL)

FreeMarker Template is an Open Source Java-based template engine to used generate text output. FreeMarker Template allows servlet-based applications to allow separation between the appearance of the page from the application logic populating the content, which gets populated from the server.

OpenAnnotate leverages FreeMarker Template to generate HTML markup for the main page, as well as summary pages.

Reference: [http://freemarker.sourceforge.net/](http://freemarker.sourceforge.net/)

###jQuery

jQuery is a cross-browser Open Source Javascript Library that "simplifies HTML document traversing, event handling, animating, and Ajax interactions." jQuery provides an extensive API allowing abstraction from handling browser inconsistencies.

OpenAnnotate leverages jQuery for accessing and manipulating DOM elements, including event binding and handling.

Reference: [http://jquery.com/](http://jquery.com/)

###Jackson

Jackson is an Open Source JSON processor written in Java. Jackson provides an API, allowing fast, configurable parsing and generating of JSON objects via Java code.

OpenAnnotate leverages Jackson to generate JSON representation of annotations stored on the server for the client, as well as parsing client side JSON parameters that are passed back to the server for saving or deletion.

Reference: [http://jackson.codehaus.org/](http://jackson.codehaus.org/)

###Spring Framework, version 3.0.5

Spring Framework is a Java-based Open Source Framework. Spring MVC is a module that implements their own model-view-controller framework, helping to create separation between the front end and the back end functionality.

OpenAnnotate leverages Spring MVC to enforce authentication, provide servlet mappings, and organize the server side application.

Reference: [http://www.springsource.org](http://www.springsource.org/)

##TSG OpenContent (Web Services Layer)

OpenContent is a TSG Open Source set of REST web services that serves as an abstraction layer between Enterprise Content Management (ECM) platform components and user applications.

OpenAnnotate leverages OpenContent to save and retrieve annotations from the data repository, and request image renditions from a transformation engine.

Reference: [http://www.tsgrp.com/Open\_Source/OpenContent/open-content.jsp](http://www.tsgrp.com/Open_Source/OpenContent/open-content.jsp)

##XFDF Annotations

OpenAnnotate stores annotation data in XFDF format. XFDF (XML Forms Data Format) is a standard format for representing forms data and annotations in a PDF document. As a result, OpenAnnotate supports the display of annotations created by other applications that also utilize XFDF format, and vice versa.

The following XFDF annotation types are currently supported by OpenAnnotate:

- Rectangle
- Oval
- Line
- Arrow
- Note
- Highlight
- Strikethrough
- Caret (Insert Text)
- Replace Text (currently 'read only' but may be added in a future version of OpenAnnotate)

OpenAnnotate manages annotation data for each user in a separate XFDF file. Users are able to edit their own annotations, but not annotations of other users.

XFDF files are updated dynamically when a save or delete is invoked from an instance of OpenAnnotate. The application provides the annotation(s) that need to be modified within the XFDF stored on the server, makes a request to OpenContent to retrieve the existing XFDF, makes the necessary modification, and submits a save request of the file to OpenContent.

Reference: [http://partners.adobe.com/public/developer/en/xml/xfdf\_2.0.pdf](http://partners.adobe.com/public/developer/en/xml/xfdf_2.0.pdf)

##PNG Images

PNG (Portable Network Graphics) is an extensible file format for the lossless, portable, well-compressed storage of raster images. PNG is designed to work well in online viewing applications, such as the Internet, so it is fully streamable with a progressive display option.

OpenAnnotate displays document pages as PNG images, allowing users to view and annotate the document directly from their web browser instead of from a viewing application installed on their local PC.

Reference: [http://www.w3.org/TR/PNG/](http://www.w3.org/TR/PNG/)

##Data Repository

OpenAnnotate stores and retrieves document content and annotations from a data repository. OpenAnnotate leverages TSG OpenContent to access the data repository. See ECM Systems Integration section for details on supported platforms.

##Transformation Engine

OpenAnnotate transforms a document into PNG images before displaying to the user. OpenAnnotate leverages TSG OpenContent to access the transformation engine. See Transformation Engines Integration section for details on supported platforms.

#External Integrations

##ECM Systems

###Documentum

OpenAnnotate annotations are stored in the Documentum repository according to the architecture described below. There are no additional repository configurations required to support OpenAnnotate; OpenAnnotate can integrate with any out of box Documentum repository provided the repository version is supported by TSG OpenContent.

##Transformation Engines

###ImageMagick

ImageMagick is an Open Source image transformer.

Leveraging the ImageMagick API, OpenContent is able to submit a request for an individual page to be rendered to PNG based upon a request from OpenAnnotate, and returns that page. The size and resolution of the file are set as part of the API call.

ImageMagick ideally requires an installation on a server.

##iText Extraction Engine

iText is an open source library for creating and manipulating PDF files in Java.

OpenAnnotate leverages the iText library for extracting the text from a PDF and determining the coordinates of the individual lines of text. The iText library is also utilized for stamping xfdf annotations onto a PDF document. This allows all users' separate xfdf annotation objects to be burned into a PDF document for easy viewing of the document's annotations in the Adobe Reader application.

##User Applications

###Documentum Webtop / CSC FirstDoc

A Documentum Webtop Connector is available for OpenAnnotate allowing a user to launch OpenAnnotate directly from Webtop by selecting a document and clicking an 'Annotate' menu option.

- The Webtop Connector verifies that a PDF rendition of the document exists and that the user has relate permission on the document, before allowing the user to annotate a document.

Because OpenAnnotate utilizes XFDF format for annotations, supported annotation types created in OpenAnnotate as well as Documentum PDF Annotation Services will be displayed in OpenAnnotate. See XFDF Annotations section for more details on supported annotation types.