Alfresco Enterprise Viewer depends on OpenContent for a ton of back end functionality. The most "time consuming" parts of Alfresco Enterprise Viewer that are generally tuned are:

## Ehcache

Some General places to look to improve your specific production environment are to properly size the OpenContent heap and caches are in ehcache.xml. If your usage patterns are that users don't end up coming back to view the same documents multiple times, you will likely want MORE `oc-content` and `oc-document-overlays` since that is the raw byte[] of the content that MuPDF keeps going to each time to get the content rather than having to go to the repository each time. `oc-pages` isn't as important in this case since the browser will cache most of the pages anyways.

```
	<!-- cache for the content of our objects -->
	<cache name="oc-content" eternal="true" maxBytesLocalHeap="150M"
		maxBytesLocalDisk="5G" memoryStoreEvictionPolicy="LRU">
		<persistence strategy="localTempSwap" />
	</cache>

	<!-- cache for the page transformations from PDFs to PNG for our objects -->
	<cache name="oc-pages" eternal="true" maxBytesLocalHeap="250M"
		maxBytesLocalDisk="5G" memoryStoreEvictionPolicy="LRU">
		<persistence strategy="localTempSwap" />
	</cache>

	<!-- cache for the overlays of our objects -->
	<cache name="oc-document-overlays" eternal="true"
		maxBytesLocalHeap="50M" maxBytesLocalDisk="5G"
		memoryStoreEvictionPolicy="LRU">
		<persistence strategy="localTempSwap" />
	</cache>
```

Optionally, in the case of "single view" usage of document, local storage can be disabled entirely. See below XML for suggested configuration:
```
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:noNamespaceSchemaLocation="../config/ehcache.xsd"
    maxBytesLocalHeap="3g">

    <!-- where to store the files written to disk on overflow -->
    <diskStore path="java.io.tmpdir"/>
    
    <!-- cache for the content of our objects -->
    <cache name="oc-content"
        maxBytesLocalHeap="1g"
        eternal="true"
        memoryStoreEvictionPolicy="LRU">
        <persistence strategy="none" />
    </cache>
    
    <!-- cache for the page transformations from PDFs to PNG for our objects -->
    <cache name="oc-pages"
        maxBytesLocalHeap="1g"
        eternal="true"
        memoryStoreEvictionPolicy="LRU">
        <persistence strategy="none" />
    </cache>
        
    <!-- cache for the overlays of our objects -->
    <cache name="oc-document-overlays"
        maxBytesLocalHeap="1g"
        eternal="true"
        memoryStoreEvictionPolicy="LRU">
        <persistence strategy="none" />
    </cache>
            
</ehcache>
```

## Pdfium / Ghostscript / MuPDF
Every page of a document is transformed using either Pdfium, Ghostscript, or MuPDF, so anything that can be done to improve the performance of this process will help.

- Use an SSD for your temporary directories
- Even better, leverage a RAM Disk/[tempfs](https://en.wikipedia.org/wiki/Tmpfs) like `/dev/shm` as that is WAY faster than even an SSD

## Alfresco Enterprise Viewer Performance
Alfresco Enterprise Viewer has a configuration to toggle if a "low-res" and a "high-res" image are requested for a page. Toggle the below property to make there be less load on the system and only load the high-resolution rather than both. There are times that the high-res call could complete before the other call if the system is really bogged down, so the less load that can be triggered in general has been found to have a positive impact at peak usage.
```progressiveReloadSteps=0```