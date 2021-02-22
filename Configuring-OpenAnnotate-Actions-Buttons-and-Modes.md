## Alfresco Enterprise Viewer Action configuration for 2.6.5350+ versions.

As of Alfresco Enterprise Viewer 2.6.5350,  we've changed the way Buttons (now called Actions) in Alfresco Enterprise Viewer, formerly OpenAnnotate, are configured to be cleaner and more flexible.  As of 2.6.5350 our configs have three major new features.  1) You can now configure what buttons should appear in each mode individually, as well as the order they appear in the toolbar, 2) You can add Action types to whitelist, rather than listing each button individually, and 3) You can configure where actions appear and what they look like  

To accommodate individual configurations for each mode we now have more variables.

### AEV.ActionTypes

Enabled configurations by mode.  A supplemental whitelist for each mode, that determines what ADDITIONAL actions should be included for that mode:


#### enableModes
Note: This way shows how to disable a mode through properties, not through excluding it from a build
To disable a mode in OpenAnnotate, change any (t:Mode) enabledAction to the specific modes you want to be enabled. For instance, if we only wanted to enable Annotation mode and edit mode, then your properties will go from:
> enabledEditActions=(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),\
(t:Mode),(t:PageEntry),(save,--showAtAllSizes),(t:DocumentManipulation,--showAtAllSizes),(t:Help)
enabledOpenViewerActions=(t:Navigation),(prevPage,nextPage, zoomIn,zoomOut,--isSmallScreen),\
(t:Mode),(t:PageEntry),(printAnnotatedPdf),(t:DocumentManipulation,--showAtAllSizes),(mouse),(t:Help)

to:
> enabledEditActions=(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),\
(annotationMode,editMode),(t:PageEntry),(save,--showAtAllSizes),(rotatePageCounterClockwise,rotatePageClockwise,--showAtAllSizes),(t:Help)
enabledOpenViewerActions=(t:Navigation),(prevPage,nextPage, zoomIn,zoomOut,--isSmallScreen),\
(annotationMode,editMode),(t:PageEntry),(printAnnotatedPdf),(rotatePageCounterClockwise,rotatePageClockwise,--showAtAllSizes),(mouse),(t:Help)

#### enabledAnnotationActions
The Actions enabled in annotation mode.

Default Value: `(t:Navigation),(prevPage,nextPage, zoomIn,zoomOut,--isSmallScreen),
(t:Mode),d(t:Download,--dropdownLabel-Downloads,--dropdownIcon-download-alt),(t:AnnotationManipulation),
(t:Misc),d(t:Text,--dropdownLabel-Text Annotations,--dropdownIcon-text-background),
d(t:Color,--dropdownLabel-Color Picker,--dropdownIcon-OA-Color),
d(drawLine,drawArrow,drawEllipse,drawRectangle,drawBox,textbox,freeDraw,--dropdownLabel-Drawing Tools,--dropdownIcon-pencil),
d(approvedStamp,reviewedStamp,acceptStamp,rejectStamp,pageSizedCheckmarkStamp,--dropdownLabel-Stamps,--dropdownIcon-OA-Stamp),(t:Compare),
(save,--isSmallScreen),(stickyNote,--isSmallScreen),(highlight,--isSmallScreen),(t:Help),(t:Collaboration,t:Summary,--sidebar)`

#### enabledRedactionActions
The Actions enabled in redaction mode.

Default Value: `(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),
(t:Mode),(save,--showAtAllSizes),(mouse),(drawRedaction,textRedaction,--showAtAllSizes),(t:Help)`

#### enabledIndexerActions
The Actions enabled in indexing mode.

Default Value: `(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),(selectText),(t:Help)`

#### enabledEditActions
The Actions enabled in document editing mode.

Default Value: `(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),
(t:Mode),(save,--showAtAllSizes),(t:DocumentManipulation,--showAtAllSizes),(sectionPdfDocument,--showAtAllSizes),(t:Help)`

#### enabledPageSelectActions
The Actions enabled in document page selecting mode.  No additional actions are configured by default

Default Value: `(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),(t:Help)`


#### enabledSignatureActions
The Actions enabled in document signing mode.

Default Value: `(t:Navigation),(prevPage,nextPage,zoomIn,zoomOut,--isSmallScreen),
(t:Mode),(save,--showAtAllSizes),(mouse),(signature),(t:Help)`


#### enabledOpenViewerActions
The Actions enabled in the quick document viewing mode.

Default Value: `(t:Navigation),(prevPage,nextPage, zoomIn,zoomOut,--isSmallScreen),
(t:Mode),(printAnnotatedPdf),(t:DocumentManipulation,--showAtAllSizes),(mouse),(t:Help)`

Notice that in the values listed here, types are prefixed with "t:". For Actions simply use the action ID, for types use the type name, prefixed with "t:". See the full list and description of Action Types below, taken from baseAction.js:

### AEV.ActionTypes

```
/**
 * Action which change the mode Alfresco Enterprise Viewer is currently in.
 */
MODE: "Mode", 
```

Actions that belong to this type: `annotationMode`,`redactMode`,`editMode`,`signatureMode`

```
/**
 * Actions which require the document being viewed to be a  PDF to function.
 */
PDF: "Pdf",
```

Actions that belong to this type: `drawRedaction`, `signature`, `rotatePageClockwise`, `rotatePageCounterClockwise`, `selectText`, `strikeout`, `insertText`, `replaceText`, `annotatedPdf`, `unannotatedPdf`, `offlineAnnotatedPdf`, `extractPdfPages`, `printAnnotatedPdf`, `controlledPrintAnnotatedPdf`, `checkinOfflineAnnotatedPdf`

```
/**
 * Actions which require the document to have multiple pages.
 */
MULTI_PAGE: "MultiPage"
```

Actions that belong to this type: `extractPdfPages`,`nextPage`,`prevPage`,`sectionPdfDocument`

```
/**
 * Actions related to navigating the document.
 */
NAVIGATION: "Navigation",
```

Actions that belong to this type: `zoomIn`,`zoomOut`,`fitWidth`,`fitHeight`, `nextPage`, `prevPage`

```
/**
 * Actions related to changing the zoom level of the document being viewed.
 */
ZOOM: "Zoom",
```

Actions that belong to this type: `zoomIn`,`zoomOut`,`fitWidth`,`fitHeight`

```
/**
 * Actions that once selected, remain active until the tool is used.  Currently these are all actions for 
 * creating annotations or annotation-like objects.  
 */
TOOL: "Tool",
```

Actions that belong to this type: `mouse`, `drawRedaction`, `signature`, `stickyNote`, `drawLine`, `drawArrow`, `drawRectangle`, `textbox`, `drawEllipse`, `freeDraw`, `selectText`, `highlight`, `strikeout`, `insertText`, `replaceText`, `acceptStamp`, `approvedStamp`, `pageSizedCheckmarkStamp`, `rejectStamp`, `reviewedStamp`

```
/**
 * Actions that once selected, remain active until the they are selected again.  Toggle actions might also
 * have different behaviors between when they are selected and de-selected.
 */
TOGGLE: "Toggle",
```

Actions that belong to this type: `toggleAnnotations`, `keepToolSelected`, `extractPdfPages`, `compareDoc`, `syncScroll`, `sectionPdfDocument`

```
/**
 * Actions that in some form download or export the document being viewed.
 */
DOWNLOAD: "Download",
```

Actions that belong to this type: `annotatedPdf`, `unannotatedPdf`, `offlineAnnotatedPdf`, `extractPdfPages`, `printAnnotatedPdf`, `controlledPrintAnnotatedPdf`, `sectionPdfDocument`

```
/**
 * Actions that create annotations on the document.
 */
ANNOTATION: "Annotation",
```

Actions that belong to this type: `stickyNote`, `drawLine`, `drawArrow`, `drawRectangle`, `textbox`, `drawEllipse`, `freeDraw`, `highlight`, `strikeout`, `insertText`, `replaceText`, `acceptStamp`, `approvedStamp`, `pageSizedCheckmarkStamp`, `rejectStamp`, `reviewedStamp`, `undo`, `redo`, `checkinOfflineAnnotatedPdf`

```
/**
 * Actions that manipulate/related-to annotations but do not create then.
 */
ANNOTATION_MANIPULATION: "AnnotationManipulation",
```

Actions that belong to this type: `save`, `undo`, `redo`, `refresh`, `toggleAnnotations`

```
/**
 * Actions that create/draw annotations on the document using Raphael.
 */
DRAWING: "Drawing",
```

Actions that belong to this type: `drawLine`, `drawArrow`, `drawRectangle`, `textbox`, `drawEllipse`, `freeDraw`, `drawRedaction`

```
/**
 * Actions that create/draw annotations that are attached to the document's text.
 */
TEXT: "Text",
```

Actions that belong to this type: `selectText`, `highlight`, `strikeout`, `insertText`, `replaceText`

```
/**
 * Actions that create annotations which are a static or dynmaic image on the doucment.
 */
STAMP: "Stamp",
```

Actions that belong to this type: `acceptStamp`, `approvedStamp`, `pageSizedCheckmarkStamp`, `rejectStamp`, `reviewedStamp`, `signature`

```
/**
 * Miscellaneous. Actions that create annotations and do not fit into any other type.
 */
MISC: "Misc",
```

Actions that belong to this type: `mouse`, `stickyNote`, `keepToolSelected`, `addAttachment`

```
/**
 * Actions that can permanently modify the document itself.
 */
DOCUMENT_MANIPULATION: "DocumentManipulation",
```

Actions that belong to this type: `rotatePagerClockwise`, `rotatePageCounterClockwise`

```
/**
 * Actions relating to the annotation summary.
 */
SUMMARY: "Summary",
```

Actions that belong to this type: `printSummary`, `exportSummary`

```
/**
 *  Actions relating to readct all search button in the readction mode.
 */
SEARCH: "Search",
```

Actions that belong to this type: `redactSearchResults`

```
/**
 * Actions that related to comparing the current document with another document within Alfresco Enterprise Viewer. 
 */
COMPARE: "Compare",
```

Actions that belong to this type: `compareDoc`, `syncScroll`
```
/**
 * Actions that should be collapsed into the 'Tools' dropdown when the screen is a small size.
 */
SMALL_DROPDOWN: "Smalldropdown",
```
Actions that belong to this type: `sectionPdfDocument`

```
/**
 * Actions that refer the user to help or tutorials that show them how to use Alfresco Enterprise Viewer.
 */
HELP: "Help"
```
Actions that belong to this type: `help`

```
/**
 * Actions that should be used only if the document has sections.
 */
SECTIONED: "Sectioned"
```
Actions that belong to this type: `printSectionsAction`.

**Note** : The `printSectionsAction` action and the `SECTIONED` action type was developed alongside a new property, `determineSectionsFromProperty` that can allow you to parse sections automatically for your document based on a document property. `determineSectionsFromProperty` defaults to `false`, but should be equal to the name of the property if you want to turn on the feature. As of revision 6028, setting the property to a value other than false will land the *value* of that document property (if it exists) on `SessionInfo.sectionsFromProperty`. From there, you will need to provide extra code to build up the actual section objects, through a project override or another mechanism. An example of this can be found in revision 6029.

```
/**
 * Actions that can be used by non-sectioned documents. 
 */
NONSECTIONED: "NonSectioned"
```
Actions that belong to this type: `printAnnotatedPdf`.


## Configuring Toolbar/Action Groups

The order and grouping of actions is controlled by enclosing each group of actions or types within parenthesis.  A comma separated list of these groups determines how the toolbar appears in AEV.  The AEV logo, load time, and color picker are currently not configurable and will always appear in set positions.  

Dropdowns are configured by adding dropdown specific properties within the group.  For example, the type `Download` can be set as a dropdown using the following: `d(t:Download,--dropdownLabel-Downloads,--dropdownIcon-download-alt)`. The 'd' surrounding the group configures it to be a dropdown. 

Properties relating to dropdowns: 
* --dropdownLabel - sets the dropdownLabel to the specified value. Defaults to an empty string.
* --dropdownIcon - sets the dropdownIcon to the specified value. Defaults to chevron-down. These refers to glyphicon values which can be found at https://getbootstrap.com/docs/3.3/components/#glyphicons-glyphs

Other properties relating to toolbar groups include:

* --isSmallScreen - ensures the group will appear in small screen mode only. Defaults to false.
* --showAtAllSizes - ensures the group will appear in both large and small screens. Defaults to false. 

(Note: true/false properties are true if they exist in the group configuration, false otherwise.)

Example redaction mode configuration: `(t:Mode),(save,--showAtAllSizes),(mouse),(drawRedaction)` 
Would result in four groups in the toolbar when using redaction mode, in the same order as they appear above.  The second group has one action (save) that will appear in all size modes.  
## Legacy Button Configuration

Previous to Alfresco Enterprise Viewer, the button configuration was a simple Whitelist of the buttons that should be included for ALL modes.  Buttons can be added / remove by their id.

#### enabledButtons
This is the list of buttons that are enabled and will therefore appear on the Alfresco Enterprise Viewer toolbar for user interaction. To remove a button from the toolbar, remove it from the list of buttons in this property. The default is that all buttons are enabled.

Default Value:

    prevPage,pageEntry,nextPage,zoomOut,zoomIn,fitWidth,fitHeight,save,undo,redo,refresh,annotatedPdf,offlineAnnotatedPdf,checkinOfflineAnnotatedPdf,extractPdfPages,toggleAnnotations,mouse,stickyNote,signature,approvedStamp,acceptStamp,rejectStamp,reviewedStamp,drawLine,drawArrow,drawEllipse,drawRect,drawRedaction,selectText,highlight,strikeout,insertText,keepToolSelected,help