## Sample Rebel.xml Configuration

This example shows mapping some Java classes as well as static resources.  Setup should be similar to any other project, the big advantage here being that we can reload static resources (html, js, and css) without restarting the server.

Note that the link target should be where the files are mapped on the server, such as localhost/openannotate/js below.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<application xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.zeroturnaround.com" xsi:schemaLocation="http://www.zeroturnaround.com http://www.zeroturnaround.com/alderaan/rebel-2_0.xsd">

	<classpath>
		<dir name="C:/Projects/annotationtool/trunk/code/out/production/code">
		</dir>

		<dir name="C:\Projects\annotationtool\trunk\code\src\main\webapp\WEB-INF\freemarker">
		</dir>

	</classpath>

	<web>
		<link target="js/">
			<dir name="C:\Projects\annotationtool\trunk\code\src\main\webapp\js"/>
		</link>
		<link target="css/">
			<dir name="C:\Projects\annotationtool\trunk\code\src\main\webapp\css"/>
		</link>
	</web>

</application>
```