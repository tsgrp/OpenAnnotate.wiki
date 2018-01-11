As of OpenAnnotate 2.6,  we've changed the way Buttons (now called Actions) in OpenAnnotate are configured to be cleaner and more flexible.  As of 2.6 our configs have two major new features.  1) You can now configure what buttons should appear in each mode individually, and 2) You can add Action types to whitelist, rather than listing each button individually.  

To accommodate individual configurations for each mode we now have more variables.

#### enabledActionsAllModes
The Actions and Types whitelisted in this property will be available in ALL OpenAnnotate modes.

Default Value `t:Navigation,t:Help`

Notice that in the values listed here, types are prefixed with `"t:"`.  For Actions simply use the action ID, for types use the type name, prefixed with `"t:"`.  See the full list and description of Action Types below, taken from `baseAction.js`:

### OA.ActionTypes
```
/**
 * Action which change the mode OpenAnnotate is currently in.
 */
MODE: "Mode", 

/**
 * Actions which require the document to have multiple pages.
 */
MULTI_PAGE: "MultiPage",

/**
 * Actions which require the document being viewed to be a  PDF to function.
 */
PDF: "Pdf",

/**
 * Actions related to navigating the document.
 */
NAVIGATION: "Navigation",

/**
 * Actions related to changing the zoom level of the document being viewed.
 */
ZOOM: "Zoom",

/**
 * Actions that once selected, remain active until the tool is used.  Currently these are all actions for 
 * creating annotations or annotation-like objects.  
 */
TOOL: "Tool",

/**
 * Actions that once selected, remain active until the they are selected again.  Toggle actions might also
 * have different behaviors between when they are selected and de-selected.
 */
TOGGLE: "Toggle",

/**
 * Actions that in some form download or export the document being viewed.
 */
DOWNLOAD: "Download",

/**
 * Actions that create annotations on the document.
 */
ANNOTATION: "Annotation",

/**
 * Actions that manipulate/related-to annotations but do not create then.
 */
ANNOTATION_MANIPULATION: "AnnotationManipulation",

/**
 * Actions that create/draw annotations on the document using Raphael.
 */
DRAWING: "Drawing",

/**
 * Actions that create/draw annotations that are attached to the document's text.
 */
TEXT: "Text",

/**
 * Actions that create annotations which are a static or dynmaic image on the doucment.
 */
STAMP: "Stamp",

/**
 * Miscellaneous. Actions that create annotations and do not fit into any other type.
 */
MISC: "Misc",

/**
 * Actions that can permanently modify the document itself.
 */
DOCUMENT_MANIPULATION: "DocumentManipulation",

/**
 * Actions relating to the annotation summary.
 */
SUMMARY: "Summary",

/**
 * Actions that related to comparing the current document with another document within OpenAnnotate. 
 */
COMPARE: "Compare",

/**
 * Actions that should be collapsed into the 'Tools' dropdown when the screen is a small size.
 */
SMALL_DROPDOWN: "Smalldropdown",

/**
 * Actions that refer the user to help or tutorials that show them how to use OpenAnnotate.
 */
HELP: "Help"
```

### enabledAnnotationActions
The Actions enabled in annotation mode.

Default Value: `t:Mode,t:Compare,t:Download,t:Annotation,t:AnnotationManipulation,selectText,t:Summary`