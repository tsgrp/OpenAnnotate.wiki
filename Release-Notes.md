## 2017 – Q3
### Added ###

- **Localization**: The OpenAnnotate interface’s text can now appear in the user’s native language!  Currently we English and French are supported, but support for more languages as more clients get hands-on with localization., and clients can easily localize to their chosen languages by creating a simple text file with the proper localizations. 
- **OpenViewer**: Added a hyper-lightweight viewing mode to OpenAnnotate, OpenViewer, aimed at viewing documents lightning fast. It is comparable in speed to PDFJS and allows users to switch into OpenAnntoate’s various modes (Annotation, Redaction, etc.) [link]
- **Performance Updates**: Along with the release of OpenViewer, we’ve done a lot of performance performance enhancements. tweaking with OpenAnnotate and it’s running faster than ever!
- **Suggested Redactios**: OpenRedact will now prompt users with suggested items for redaction, such as Social Security Numbers, or other PII that it identifies by scanning the document’s text, streamlining document redaction. [link] 
- **Thumbnail View**: Thumbnails of all of a document’s pages will now be shown in OpenAnnotate.  Users will now be able to navigate the document using these thumbnails. [screenshot]
- **Page Reordering**: New to Edit mode is the ability to reorder a document’s pages.  Using Edit Mode, the new page order can be saved permanently to a new version.is saved as a new version.
- **Richtext Comments**: Users can now make their comments in bold or italics in OpenAnnotate. [screenshot]
- **Highlighting for non OCR Scanned Documents**: OpenAnnotate now allows users to highlight documents, even when there is no text.  A freedraw highlighter will be dynamically used on any pages not containing text.
- **Hyperlink Detection**: OpenAnnotate now discovers weblinks in a PDF’s text and allows the user to navigate to them.


## 2017 – Q2
### Added ###

- **New Annotations**: Users can now view File Attachment Annotations and create Replacement Text annotations. [screenshot]
- **Rotate Pages & Edit Mode**: A documents pages can now be rotated during viewing, in the all new Edit Mode, these rotations can saved permanently.  This feature is useful for correcting documents which were scanned incorrectly. [screenshot]
- **Start Where youYou Left Off**: OpenAnnotate now remembers the last page a user was viewing if they return to a document, and ask if they’d like to immediately return there. [screenshot]
- **Print Annotated Document**: Users can now print an annotated document directly in OpenAnnotate with the click of a button.




## 2017 – Q1
### Added ###

- **Dynamic Stamp Annotations**: The image for the “Approved” Stamp is now dynamically generated and includes the user’s name and date of approval. [screenshot]
- **Summary Sorting**: The annotation summary is now sorted based on a configation.  The sorting can use any number of fields from the annotation object.
- **Single Sign-On**: Added the ability to use to user Windows and Kerberos to achieve Single Sign-On for a stand-alone OpenAnnotate.
- **Auto Search**: OpenAnnotate can now be preloaded with a text search to immediately fire.  This feature is use for an integration with HPIjump directly to the search for that phrase. [link]


### Fixed ###

- **Highlight**: Various issues around highlighting were fixed, including offset highlights, and being unable to highlight certain pages.


## 2016 – Q4 
### Added ###

- **Split PDF**: Added a new function that allows a user to download a PDF that is comprised of only some pages of the source PDF. [screenshot]
- **Mode Selector**: Users can now switch between modes of OpenAnnotate (Annotation, Redaction, Signature, etc.). This option is configurable. [screenshot]
- **Large Document Performance**: Performance updates, targeted at making the viewing of large PDF documents (>1000 pages) faster.




## 2016 – Q3 
### Added ###

- **Offline Review**: Users are now allowed to download the annotated PDF, annotate it offline using Adobe Reader and reupload the PDF where the offline annotations will be integrated into the repository. [screenshot]
- **Japanese Languages Support**: Added support for users to comment and text search using Japanese characters (Kana, or Kanji). [screenshot]
- **Signature Mode**: Added a  new mode in OpenAnnotate that can be used to sign documents electronically.


## 2016 – Q2 
### Added ###

- **Compare View**: Added a Workshare Compare integration, which displays a Redline of the between the document currently being annotated and its previous version within OpenAnnotate. [screenshot]
- **Image View**: OpenAnnotate works for viewing png, jpg, gif, and tif files again.
- **Quick Search**: CTRL + F searches in OA search tab, overriding browser search.
- **Page Select Mode**: A new mode which allows OpenAnnotate to be used as a fast-loading interface to preview documents and select pages. [screenshot]
- **Picklist Comments**: Added a configuration option that allows users to comment or tag annotations with configurable but fixed set of responses. [screenshot]




## 2016 – Q1 
### Added ###

- **D2 Integration**: Added a D2 integration,that allows users to select documents in D2 for annotation in OpenAnnotate.
- **Internal links**: URLs or bookmarks appearing within the document’s text will appear and can be used for navigation. [screenshot]
- **Default Annotation Colors**: Allows users to set default color for all of their annotations.  This feature is used by the client who added it to have different colors represent different divisions.
- **Textbox Annotation**: Add the ability to use TextBox annotations, which appear as the comment’s text within a box on the document. [screenshot]
- **New Stamps**: "Review", "Accepted", Rejected" stamp annotation added. [screenshot]
- **Embedded Annotations**: Annotations that exist in the PDF’s content (not as annotation existing in the repository) can be used viewed and replied to in OpenAnnotate.  This is useful for clients needing to ingest already annotated documents.





## 2015 – Q4
### Added ###

- **Creation Date Display**: Annotation’s and Summary now display how long ago an annotation was created.
- **Indexing Mode**: Added an Integration with HPI [link] for viewing and Indexing documents all at once.
- **High-Res Viewing in Internet Explorer**: Configuration option for Higher PDF image quality in Internet Explorer.
- **Copy-Paste**: Users can now Copy and paste text content from the PDF being viewed. [screenshot]
- **Bookmarks**: Fix Bookmarks with no destination not appearing in the outline.
- **Attached Documents**: Documents Attached to PDF’s can be viewed or downloaded.
- **Stamp Annotations**: "Approved" stamp annotation added. [screenshot]

 

## 2015 – Q3 
### Added ###

- **Annotation Autosave**: Added configuration options for autosaving annotation, either every time interval, or on close. 
- **Cleanup**: Various bug fixes for ViewOnlyMode, LoadBalancing, Annotation Dialog / comment box.


## 2015 – Q2
### Added ###

- **Status Annotations**: Added Status annotations, which can be set on other user’s annotations to indicate progress. [Screenshot]
- **Text Search**: Users can now search on the text of a PDF document. [screenshot]
- **Bookmarks**: Bookmarks on PDF Documents are now visible and available for navigation in OpenAnnotate [screenshot]

 
## 2015 – Q1
### Added ###

- **Document Redaction**: OpenAnnotate can now be used to Redact Documents, with the option to save an Unredacted copy. [Screenshot]
- **Excel Export**: A Summary of all annotations on a document can now be exported to an Excel Spreadsheet.
- **Scrolling PDF View**: OpenAnnotate now has “Infinite Scrolling” for PDF documents, meaning users must no longer wait till a page is loaded to scroll forward! [screenshot]

