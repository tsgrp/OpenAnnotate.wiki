# Features:
* [Document List Sidebar View](#document-list-sidebar-view)
## Document List Sidebar View:

### Overview

The purpose of this feature is to allow a user to easily navigate between documents in AEV by displaying a list of documents in a sidebar tab. In order for this tab to show up, the `viewer.htm` request must contain the `docIdList` parameter with a comma separated list of document ids.

**Example**

Document ID List Parameter (Alfresco): 

`docIdList=workspace://SpacesStore/d7de806c-9aa6-4b14-8ff2-95b902d33d5d,workspace://SpacesStore/0ed0e588-8c70-42ad-8e77-2211e4bdd9ce,workspace://SpacesStore/0f39c66d-f414-4a06-861e-c91a3ff12335`

Document ID List Parameter (Documentum): 

`docIdList=090130da806908e9,090130da806908e2,090130da806908e5`

Full request:

`http://localhost:8082/OpenAnnotate/viewer.htm?docId=workspace://SpacesStore/fbe65690-62b2-4275-8655-f9f08778c12a&username=admin&docIdList=workspace://SpacesStore/d7de806c-9aa6-4b14-8ff2-95b902d33d5d,workspace://SpacesStore/0ed0e588-8c70-42ad-8e77-2211e4bdd9ce,workspace://SpacesStore/0f39c66d-f414-4a06-861e-c91a3ff12335`

### Configurations
**Sidebar**

By default, the document list view is enabled in the left sidebar. This can be changed by adding/removing `documentList` from the `leftSidebarModules` or `rightSidebarModules` in the `defaults.properties` file.

**Popup Notification**

When one or more invalid document ids have been passed in (causing the call to `/openContentObjects` to fail), a popup notification will be displayed in the bottom right-hand corner of the viewer by default. This can be changed by adding/removing `displayDocumentListFailed` from the `enabledPopupNotifications` configurable in the `default.properties` file.
