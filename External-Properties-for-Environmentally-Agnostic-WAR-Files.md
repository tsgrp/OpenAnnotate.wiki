TSG Best Practices encourages users to 
Note - as of Jan 2017, the only way to make an AEV war environmentally agnostic is with the shared properties method, similar to OpenContent.  Once your `shared` folder is set up (see the OC wiki: [External Properties](https://github.com/tsgrp/OpenContent/wiki/External-Properties)), the following steps should be followed:

1. Remove all environment specific properties from the war
1. Create an `openannotate-override-placeholders.properties` file in the tomcat shared classpath location.  Place environmentally specific properties in this file.

Note - for URL properties, we are working on something described below that will make this process easier.  See below:

The only environment specific properties are typically:

```properties
ocRestEndpointAddress=
clientRequestUrl=

collaborationEndpoint=
```

The following best practices can ensure the war file can be ported between multiple environments:

1. Similar to above, AEV and OpenContent must be accessible from the same server and port.  This can be a physical tie, or a proxy through Apache.
1. The `ocRestEndpointAddress` can utilize `localhost` as the host name.  So for example: `ocRestEndpointAddress=http://localhost:8080/alfresco/OpenContent`
1. The client endpoint address can be set relatively if OpenContent and Alfresco Enterprise Viewer are on the same server or an Apache proxy is in place to route the request appropriately.  For example: `clientRequestUrl=/alfresco/OpenContent`