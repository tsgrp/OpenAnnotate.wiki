Below are the build/configuration steps required to activate Alfresco Enterprise Viewer's accepted Single-Sign-On methods.

# Kerberos SSO

To build/configure SSO, update `oa-core-project.xml` 's "Authentication" bean to use the the `SpnegoKerberosSSOAuthenticationImpl`.  To test that this works before completing the below steps to configure Tomcat, you can also configure the `DebugSSOAuthenticationImpl` here.

After that, configure Tomcat and Active Directory for Spnego using the following instructions : http://spnego.sourceforge.net/spnego_tomcat.html

# SAML SSO

See ...