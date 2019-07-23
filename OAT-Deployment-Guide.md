# application.properties
Your deployment must include an `application.properties` file to specify the following properties. See the included `application.properties.sample` included in the code for more information. Typically we will place this in the /tomcat/shared directory to allow for the file to be environment specific.

```
# for ghostscript configurations
gs-configs.ghostscriptPath=/opt/gs9.23/bin
gs-configs.commandSuffix=
gs-configs.ghostscriptOptions=-dGraphicsAlphaBits=4,-dTextAlphaBits=4,-dShowAnnots=false,-dInterpolateControl=-1,-sstdout=%stderr,-dShowAcroForm=true,-q,-dNOPAUSE
gs-configs.ghostscriptUseTempFiles=false
gs-configs.ghostscriptDebugMode=false
gs-configs.ghostscriptThreadTimeout=5s
gs-configs.ghostscriptThreadKillAfter=5s

gs-configs.tempDirForFilesCachedFromNas=/shm/dev

########### TRANSFORMER -- MUPDF
mu-configs.muPath=/opt/mupdf-1.14.0
mu-configs.muCommandSuffix=
mu-configs.muOptions=
mu-configs.muUseTempFiles=false
mu-configs.muDebugMode=false
mu-configs.muThreadTimeout=5s
mu-configs.muThreadKillAfter=5s

mu-configs.tempDirForFilesCachedFromNas=/shm/dev

#optionally can use ehcache to keep items cached for longer periods of time
#spring.cache.ehcache.config=classpath:ehcache.xml
```
