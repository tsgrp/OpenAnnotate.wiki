# Zoom Administration

### NOTE: For clients, the app must be made by the _zoom owner_ that has all the users added to their zoom account. For local development you may just create one on your zoom account

### Creating a Zoom Application
 Here we are creating a zoom app that will allow us to access their APIs as well as interact with users zoom accounts
1. Create an application in the zoom marketplace: https://marketplace.zoom.us/
2. Pull open the dropdown that says Develop and click build app - select the OAuth for the app type
3. Name it whatever you would like, make it an account-level app and do not publish to the Marketplace
4. Now your app has been created. A few items to note here on the first page:
     * You will need the clientID and Client Secret Key to use as injectables in OC and AEV. Then you will also need to fill out the redirect URL and whitelist URL with the url of the path to the your OpenContent plus the zoom endpoint name. 
`Ex: http://localhost:8080/alfresco/OpenContent/annotation/zoomAuth`
5. Under the scopes section of the app setup, you will want to add the following scopes:
    * meeting:write:admin
    * user:read:admin
6. Now for injectables, in OA there are two properties we need to set:
    * zoomClientId = {Client ID From Zoom App}
    * fullyQualifiedClientUrl = {OC Rest URL} `ex: http://localhost:8080/alfresco/OpenContent`
7. For OC we have 4 properties to set:
    * zoom.redirectURL = {URL to redirect to with the zoom code} - this should be the zoomAuth endpoint 
`ex: http://localhost:8080/alfresco/OpenContent/annotation/zoomAuth`
    * zoom.clientID = {zoom client ID from app}
    * zoom.clientKey = {zoom client key from app}
    * annotation.collabEndpoint = {collaboration endpoint to write to with joinURL}

NOTE: If your collab endpoint is on https, there are extra steps you will need to perform that are detailed below

### Adding roles for users -> Won't Need for Local Development
 Here we are adding users to a role, so they have permission to interact with the zoom application and start calls from Alfresco Enterprise Viewer
1. Log in as the zoom owner
2. Head to the role management section: https://zoom.us/role
3. Add a role called developer
4. Go to the Role Settings section for the developer role we created in step 3 as we will need to set a few of the roles:
    * Under User and Permission Management - check edit for Users(View or edit user information, including the assignment of users to roles)
    * Under Dashboard - check view for Meetings(View detail information of real-time and past zoom meetings and relevant participants)
    * Under Advanced Features - check edit for Zoom for Developers, Integration, and Marketplace

### Optional: Setting up Meeting Recordings - EXPERIMENTAL 
Please note that this is an experimental feature.

We can set up Zoom meetings to automatically start recording and create related objects for the recording. The recording is stored in the cloud where we can download it and store it on the related object if wanted. This has two configurables, one part to decide if meetings should be automatically recorded and uploaded to Zooms cloud storage, and a second part to download those recordings to a related object.

In order to automatically record the Zoom meetings and upload them to Zoom's cloud storage we need to add one injectable to OC properties.
*  zoom.recordMeetings=true
    * This controls whether meetings will be automatically recorded and uploaded to Zoom's cloud storage or not

If you want to set up the meeting recordings to be downloaded and stored on a related object then we need to set up another Zoom app that will provide access to Zoom's API without requiring user authentication. If your account already has JWT Credentials then you can just open the existing JWT app and skip to step 4.
1. Create an application in the zoom marketplace: https://marketplace.zoom.us/
2. Pull open the dropdown that says Develop and click build app - select JWT for the app type
3. Name it whatever you would like and fill out the Company Name and Developer Contact Information
4. Go to App Credentials and take note of the API Key and API Secret to set in the injectables in step 5
5. Now we need to add 4 more injectables to the OC properties.
    * zoom.createMeetingRecordingObject=true
        * This controls whether a new object is created for a meeting recording each time a meeting is created. If this is set to true then the job GetMeetingRecordings needs to be set to true in order to actually download the meeting recordings. Otherwise an object will be created for the meeting recording but it will never get content set on it.
    * jobs.getMeetingRecordings.jwt.key = {API Key from the JWT app}
    * jobs.getMeetingRecordings.jwt.secret = {API Secret from the JWT app}
    * zoom.jwtTokenExpiration= {Number of seconds until the JWT token should expire}
        * This token is recreated for every call made to the API for a recording so this should be as small a value as possible depending on the speed of your system

# Making the action visible in OpenAnnotate

You will need to override the enabledAnnotationActions property to make the zoom call action appear. Copy the enabledAnnotationActions property from the defaults.properties file into your override file. Now update the property where it says toggleChat to say t:Collaboration

# Set up for local testing (For Internal Development Only)

NOTE: You will need ngrok as you need to make your server available to zoom to hit

1. Download ngrok: https://ngrok.com/, and once you have it downloaded and placed in the spot you like, open a command prompt where the ngrok.exe file is and run ngrok http 8080. Open another command prompt where the ngrok.exe file is and run ngrok http 3000
2. Update properties in OA, to use the ngrok URL from the call with 8080 instead of localhost or whatever you may have there
3. Also make sure to update your collab endpoint with the ngrok URL you get from the call with 3000
4. Repeat steps 3 and 4 with the zoom properties in OC to make sure they are using ngrok provided URLs as the server name

NOTE: What you have is a free subscription to ngrok, you are limited to a certain amount of network calls a minute. If you hit too many calls while loading a doc, just wait a minute and try to load it again

# What to do if my collaboration endpoint is on https?
You will need to import the SSL certificate into the truststore of the Java that is running OpenContent
1. Get your SSL certificate
    * The is the same certificate you have pointed your Collaboration Server at in the collaborationConfig.js file
2. Find the Java home for the Java which is running OpenContent
3. Find the truststore for this Java
    * If this is a JDK the default should be at `{JAVA_HOME}/jre/lib/security/cacerts`, if it is a JRE the default should be at `{JAVA_HOME}/lib/security/cacerts`
4. Import the certficate into the truststore using the java keytool command line tool
    * `{JAVA_HOME}/bin/keytool -import -trustcacerts -alias collaborationServerCertificate -file {THE_CERTIFICATE}.cer -keystore {TRUSTSTORE_LOCATION}`
    * The default password for the truststore should be `changeit`