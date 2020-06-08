# S3 Implementation
## Overlay Configuration
Prior to building, you will need to make an overlay in the `ocms-demo-s3` project with a `/computerName/classes/override-placeholder.properties` file. Also, create a `build-{computerName}.properties` file in the project directory. Within the `build-{computerName}.properties` file, add a property called overlay and set it to your computer's name.

`overlay={computerName}`

`ocms-demo-s3 - OC project that you will be building`

## S3 Configuration
Include the following properties in the `override-placeholder.properties` file for the S3 integration. These properties are given to you when you create your s3 user for the first time and can not be retreived after the initial creation. You can recreate new keys for use, but safely save these access keys somewhere.

`aws.region= This will set the aws region you are working within.`

`aws.accessKey= For development, use your access key from s3 for this. For client related builds, use their admin access key.`

`aws.secretAccessKey= For development, use your secret access key from s3 for this. For client related builds, use their admin secret access key.`

`aws.s3.bucket.name= This is the bucket in S3 that you will be using. Currently functionality does not let you change the bucket you are viewing documents in within the application itself.`


## LDAP Configuration
Within the same file as above we will need to configure the ldap integration so that we can ping off the internal TSG ldap for user logins. If this is for a client build, these will need to be changed. Fill out the following properties in the override-placeholder.properties file. Both of the properties will need to be encoded and use the @{username} format. 

`ldap.adminUserName= This is the username for the admin user. If you are developing locally, this can just be your encoded username.`

`ldap.adminPassword= This is the password for the admin user. If you are developing locally, this can just be your encoded username.`

## Build
With this new overlay, build an OpenContent.war using the command `gradle clean build war`. This will build a war at `/build/libs/OpenContent.war`. Put this war in your local tomcat with an OpenAnnotate.war and start your tomcat. Once your tomcat has started hit `http://localhost:8080/OpenAnnotate/login/login.htm` and you will be prompted to log in. Use your ldap login and the full key of the document that you wish to view. The key of any object can be found by clicking on the object and looking at it's properties.

`gradle clean build war - build command for the OpenContent.war`
