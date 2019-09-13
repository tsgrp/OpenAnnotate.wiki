The Traceability Matrix below verifies that all requirements have been covered by associating the requirement to individual test cases to demonstrate testing. The test scripts are and test script results are stored within TSG's internal Subversion instance.

## Document and Annotation View
Requirement ID | Requirement Description | Test Script Mapping
-------|-------|-------|
OA-DA-1	| The system shall allow a user to view a document | STS007
OA-DA-2	| The system shall display the first page of document by default | STS007
OA-DA-3	| The system shall allow a user to view the next page of a document | STS005
OA-DA-4	| The system shall allow a user to view the previous page of a document | STS005
OA-DA-5	| The system shall allow a user to scroll between pages of a document | STS005
OA-DA-6	| The system shall allow a user to enter a document page number and display that page upon entry | STS005
OA-DA-7	| The system shall display the current page number of a document | STS005
OA-DA-8	| The system shall display the total number of pages in a document | STS007
OA-DA-9	| The system shall allow a user to zoom in to a document page | STS006
OA-DA-10 | The system shall allow a user to zoom out of a document page | STS006
OA-DA-11 | The system shall allow a user to zoom to fit the document page width to the frame | STS006
OA-DA-12 | The system shall allow a user to zoom to fit the document page height to the frame | STS006
OA-DA-13 | The system shall allow a user to view document annotations | STS008
OA-DA-14 | The system shall display all annotations that exist on the current document page | STS008
OA-DA-15 | The system shall visually indicate the location of an annotation on the document page | STS008
OA-DA-16 | The system shall allow a user to view the text/comment associated with an annotation | STS008
OA-DA-17 | The system shall allow a user to view the name of the user who created an annotation | STS008
OA-DA-18 | The system shall be configurable to allow a user to view the date and time the annotation was created or modified. Date and time will be based on server settings | STS008
OA-DA-19 | The system shall display how long ago an annotation was created (X seconds, minutes, hours, days, etc.) | STS008
OA-DA-20 | The system shall automatically save annotations upon creation | STS008
OA-DA-21 | The system shall allow a user to hide the text associated with an annotation | STS008
OA-DA-22 | The system shall display annotations when a document is zoomed in | STS006
OA-DA-23 | The system shall allow a user to view a summary of all annotations for a document | STS007
OA-DA-24 | The system shall allow a user to hide the summary of all annotations for a document | STS013
OA-DA-25 | The system shall display the user, text and page number for each annotation displayed in the annotation summary | STS013 
OA-DA-26 | The system shall display the corresponding document page and annotation when a user clicks on an annotation from the annotation summary list | STS013
OA-DA-27 | The system shall allow the user to filter the annotations displayed in the annotation summary page | STS013
OA-DA-28 | The system shall allow the user to filter annotations based on a text string, created by, annotation type, and annotation status | STS013
OA-DA-29 | The system shall hide the annotations on the document when they are filtered in the annotation summary page | STS013
OA-DA-30 | The system shall allow the user to hide all annotations when viewing the document in OpenAnnotate | STS013
OA-DA-31 | The system shall allow the user to export a summary of all annotations including replies and status values to Excel | STS013
OA-DA-32 | The system shall allow the user to view a printable summary of all annotations including replies and status values in a browser window | STS013
OA-DA-33 | The system shall allow a user to view bookmarks in a document | STS019
OA-DA-34 | The system shall display the corresponding document page when a user clicks on a bookmark | STS019
OA-DA-35 | The system shall allow a user to hide the list of bookmarks for a document | STS019
OA-DA-36 | The system shall allow a user to view attachments embedded in the PDF file | STS021
OA-DA-37 | The system shall allow a user to hide attachments embedded in the PDF file | STS021
OA-DA-38 | The system shall generate a thumbnail for each page of a document | STS005
OA-DA-39 | The system shall display the corresponding document page when a user clicks on a thumbnail | STS005
OA-DA-40 | The system shall allow the user to hide the thumbnail view | STS005
OA-DA-41 | The system shall allow a user to search the text within the document for a given search entry | STS004
OA-DA-42 | The system will highlight the matching text when the user executes a text search in OpenAnnotate | STS004
OA-DA-43 | The system will allow a user to navigate (jump to) to matching instances of the searched text | STS004
OA-DA-44 | The system shall allow a user to view other users who are viewing the same document | STS018
OA-DA-45 | The system shall allow a user to view the annotations that other users have created | STS018
OA-DA-46 | The system shall allow a user to chat with other users that are viewing the same document | STS018
OA-DA-47 | The system shall maintain internal document hyperlinks | STS005
OA-DA-48 | The system shall contain the ability to display document load time information | STS005
OA-DA-49 | The system will alert the user if there are annotation widgets that OpenAnnotate does not support | STS002
OA-DA-50 | The system will display unsupported annotation types (i.e. cloud) as a sticky note | STS002
OA-DA-51 | OpenAnnotate interface will display in the language specified by the operating system, provided the appropriate localization file is created and installed | STS001
