# Microsoft Teams Administration

## Prerequisites:
* An Azure account with an active subscription
* An Azure AD Tenant 

## Creating a Microsoft Azure Active Directory Application
Here we are creating a Microsoft Teams app in Azure AD that will allow us to access their API endpoints as well as interact with your organization’s Microsoft office accounts.

### Registering Your Application and Configuring its Settings in Azure AD
1. Sign in to the **Azure Portal**
2. If your account gives you access to more than one tenant, select your account in the upper right hand corner. Set your portal session to the Azure AD tenant that you want.
3. Search for and select **Azure Active Directory**. Under Manage, select **App Registrations** and then click **New registration**.
4. When the **Register an application** page appears, enter your application’s registration information:
     * **Name**: any name you want
     * **Supported Account Types**: Select **Accounts in any organizational directory**
     * **Redirect URI**: Choose **Web** and fill out the url of the path to your OpenContent plus the Teams endpoint name. `ex: http://localhost:8080/alfresco/OpenContent/annotation/teamsAuth`
5. When finished, click **Register** and you will be taken to the Overview display. Copy and save the **Application (client) ID**. You will need it to use as an injectable in OC and AEV.
6. Go to **Certificates & secrets** and create a new client secret. Copy and save this secret because you will need it to use as an injectable in OC.
7. Go to **API Permissions**
     * You should already have the **User.Read** permission. Keep it.
     * Select **Add a permission**. 
     * Navigate to **Microsoft Graph** -> **Delegated Permissions** -> **OnlineMeetings** -> Select and add the **OnlineMeetings.ReadWrite** permission


NOTE:
1. By default, all users are allowed to consent to applications for permissions that don’t require consent, including the permissions added above. If your Global Administrator has disabled user consent, follow [this guide](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/assign-user-or-group-access-portal) on how to assign users or groups to your application. Only an administrator account or owner of the application can assign users.
2. By default, Microsoft Teams guest access is turned off. Therefore, only users within the organization will be able to start Microsoft Teams meetings with this action.

# Configure injectables in AEV and OC
1. For AEV, you will need to set the following properties:
     * teamsClientId={Client id from app (step 5 above)}
     * fullyQualifiedClientUrl={OC Rest URL} `ex. http://localhost:8080/alfresco/OpenContent`
2. For OC, you will need to set the following properties:
     * teams.redirectURL={URL to redirect to with the teams code} - this should be the teamsAuth endpoint `ex: http//localhost:8080/alfresco/OpenContent/annotation/teamsAuth`
     * teams.clientId={Client id from app (step 5 above)}
     * teams.clientSecret={client secret from app (step 6 above)}
     * annotation.collabEndpoint={collaboration endpoint to write to with joinURL}

NOTE: If your collab endpoint is on https, there are extra steps you will need to perform that are detailed below

### Make the Action Visible in Alfresco Enterprise Viewer
You will need to override the `enabledAnnotationActions` property to make the Microsoft Teams call action appear. Copy the `enabledAnnotationActions` property from the `defaults.properties` file into your override file. Now add the `teamsCall` action to the `enabledAnnotationActions` or add the entire `t:Collaboration` in order to add all collaboration actions.

# What to do if my collaboration endpoint is on https?
You will need to import the SSL certificate into the truststore of the Java that is running OpenContent
1. Get your SSL certificate
    * The is the same certificate you have pointed your Collaboration Server at in the `collaborationConfig.js` file
2. Find the Java home for the Java which is running OpenContent
3. Find the truststore for this Java
    * If this is a JDK the default should be at `{JAVA_HOME}/jre/lib/security/cacerts`, if it is a JRE the default should be at `{JAVA_HOME}/lib/security/cacerts`
4. Import the certficate into the truststore using the java keytool command line tool
    * `{JAVA_HOME}/bin/keytool -import -trustcacerts -alias collaborationServerCertificate -file {THE_CERTIFICATE}.cer -keystore {TRUSTSTORE_LOCATION}`
    * The default password for the truststore should be `changeit`