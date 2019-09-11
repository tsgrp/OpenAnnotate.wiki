## Introduction
OpenAnnotate is a tool that allows a user to create, share, and view annotations on a document.  The tool integrates with rendering software to convert the pages of a document into PNG images that can be viewed and annotated though any web browser, eliminating the dependency on specific client viewing applications.  This tool can run as a standalone tool, or can be launched via existing client interfaces such as TSG’s OpenContent Management Suite, OpenText (Documentum) interfaces and Alfresco interfaces.

## Purpose and Scope
This document will describe the requirements and constraints to follow in building this system. The intended audience for this document includes the application owner, the project manager, development team, and clients.

## Application Interface
The user interfaces can be accessed through Microsoft Internet Explorer 11+, Mozilla Firefox, and Google Chrome browsers.
* OpenAnnotate can be configured to interface with the following software:
* OpenContent Management Suite
* OpenText/Documentum Webtop
* OpenText/Documentum D2 (embedded or launch in new tab)
* FirstDoc
* CARA
* Alfresco Share (embedded or launch in new tab)
* Alfresco Development Framework (ADF)
* Custom application

## Functional Requirements 
### Document and Annotation View
### Form Controls
Req ID| Requirement Text
-------- | ----
OA-DA-1	| The system shall allow a user to view a document
OA-DA-2	| The system shall display the first page of document by default
OA-DA-3	| The system shall allow a user to view the next page of a document
OA-DA-4	| The system shall allow a user to view the previous page of a document
OA-DA-5	| The system shall allow a user to scroll between pages of a document.
OA-DA-6	| The system shall allow a user to enter a document page number and display that page upon entry
OA-DA-7	| The system shall display the current page number of a document
OA-DA-8	| The system shall display the total number of pages in a document
OA-DA-9	| The system shall allow a user to zoom in to a document page
OA-DA-10 | The system shall allow a user to zoom out of a document page
OA-DA-11 | The system shall allow a user to zoom to fit the document page width to the frame
OA-DA-12 | The system shall allow a user to zoom to fit the document page height to the frame
OA-DA-13 | The system shall allow a user to view document annotations
OA-DA-14 | The system shall display all annotations that exist on the current document page
OA-DA-15 | The system shall visually indicate the location of an annotation on the document page
OA-DA-16 | The system shall allow a user to view the text/comment associated with an annotation
OA-DA-17 | The system shall allow a user to view the name of the user who created an annotation
OA-DA-18 | The system shall be configurable to allow a user to view the date and time the annotation was created or modified. Date and time will be based on server settings.
OA-DA-19 | The system shall display how long ago an annotation was created (X seconds, minutes, hours, days, etc.)
OA-DA-20 | The system shall automatically save annotations upon creation.
OA-DA-21 | The system shall allow a user to hide the text associated with an annotation
OA-DA-22 | The system shall display annotations when a document is zoomed in
OA-DA-23 | The system shall allow a user to view a summary of all annotations for a document
OA-DA-24 | The system shall allow a user to hide the summary of all annotations for a document
OA-DA-25 | The system shall display the user, text and page number for each annotation displayed in the annotation summary
OA-DA-26 | The system shall display the corresponding document page and annotation when a user clicks on an annotation from the annotation summary list
OA-DA-27 | The system shall allow the user to filter the annotations displayed in the annotation summary page.
OA-DA-28 | The system shall allow the user to filter annotations based on a text string, created by, annotation type, and annotation status.
OA-DA-29 | The system shall hide the annotations on the document when they are filtered in the annotation summary page.
OA-DA-30 | The system shall allow the user to hide all annotations when viewing the document in OpenAnnotate
OA-DA-31 | The system shall allow the user to export a summary of all annotations including replies and status values to Excel 
OA-DA-32 | The system shall allow the user to view a printable summary of all annotations including replies and status values in a browser window.
OA-DA-33 | The system shall allow a user to view bookmarks in a document
OA-DA-34 | The system shall display the corresponding document page when a user clicks on a bookmark
OA-DA-35 | The system shall allow a user to hide the list of bookmarks for a document
OA-DA-36 | The system shall allow a user to view attachments embedded in the PDF file.
OA-DA-37 | The system shall allow a user to hide attachments embedded in the PDF file 
OA-DA-38 | The system shall generate a thumbnail for each page of a document
OA-DA-39 | The system shall display the corresponding document page when a user clicks on a thumbnail
OA-DA-40 | The system shall allow the user to hide the thumbnail view
OA-DA-41 | The system shall allow a user to search the text within the document for a given search entry
OA-DA-42 | The system will highlight the matching text when the user executes a text search in OpenAnnotate
OA-DA-43 | The system will allow a user to navigate (jump to) to matching instances of the searched text.
OA-DA-44 | The system shall allow a user to view other users who are viewing the same document 
OA-DA-45 | The system shall allow a user to view the annotations that other users have created
OA-DA-46 | The system shall allow a user to chat with other users that are viewing the same document
OA-DA-47 | The system shall maintain internal document hyperlinks
OA-DA-48 | The system shall contain the ability to display document load time information
OA-DA-49 | The system will alert the user if there are PDF widgets that it cannot display.
OA-DA-50 | OpenAnnotate interface will display in the language specified by the operating system, provided the appropriate localization file is created and installed.

