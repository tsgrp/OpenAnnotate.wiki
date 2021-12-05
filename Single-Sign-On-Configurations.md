These steps are for building the OpenAnnotate D2 plug-in. There seems to be a sparsity of instruction for doing so on 4.1, so this guide is geared towards building it for 4.1 and above; versions before 4.0 don't require a plug-in.

# Kerberos SSO

To build/configure SSO, update `oa-core-project.xml` 's "Authentication" bean to use the the `SpnegoKerberosSSOAuthenticationImpl`.  To test that this works before completing the below steps to configure Tomcat, you can also configure the `DebugSSOAuthenticationImpl` here.

After that, configure Tomcat and Active Directory for Spnego using the following instructions : http://spnego.sourceforge.net/spnego_tomcat.html

# SAML SSO

See ...