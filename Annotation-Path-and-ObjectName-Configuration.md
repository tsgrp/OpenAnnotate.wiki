The path annotation objects get saved to, as well as those annotation object's names can be configured using placeholders.  The two configuration variables in OpenContent handle annotation path and annotation name respectively:

`annotation.annotationPath=`

`annotation.annotationObjectNameParams=`

The path property itself can be set to a static path, such as:

`annotation.annotationPath=/Annotations/`

Alternatively both the path and annotation name variables can include dynamic placeholders, such as:

`annotation.annotationPath=/Annotations/%docName%`

Below is a list of all possible placeholders and what they correspond to.

`%{docName}%` - The objectName of the document the annotation is applied to.

`%{objectId}%` - The r_object_id of the document the annotation is applied to.

`%{title}%` - The display name of the Annotator who owns the annotation object.

`%{UUID}%` - A unique ID generated when the annotation folder / object is created.
