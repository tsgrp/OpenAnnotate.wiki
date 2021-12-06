Below are the build/configuration steps required to activate Alfresco Enterprise Viewer's accepted Single-Sign-On methods.

# Kerberos SSO

To build/configure SSO, update `oa-core-project.xml` 's "Authentication" bean to use the the `SpnegoKerberosSSOAuthenticationImpl`.  To test that this works before completing the below steps to configure Tomcat, you can also configure the `DebugSSOAuthenticationImpl` here.  Note that all the auth implementations get built in by default, so this change should not require a rebuild.

After that, configure Tomcat and Active Directory for Spnego using the following instructions : http://spnego.sourceforge.net/spnego_tomcat.html

# SAML SSO

Build AEV using the `saml-sso` overlay.  This modifies the `web.xml`, `security-context.xml`, and `oa-core-project.xml`.  It also will add the follow .properties properties in overrides-placeholders.properties, `entityId`, `entityBaseURL`, `metadata.file` as well as `metadata.xml`.  These properties as well as "keyManager" in `oa-security-context-override.xml` will need to configured to match your specific SSO server.

For configuring SAML locally, https://dev-805090.okta.com/ is used (https://dev-805090-admin.okta.com/admin/app/tsgdev805090_ocmslb_1/instance/0oaa9n06fKfupikUB4x6/#tab-general for admin)

See also https://github.com/tsgrp/HPI/wiki/Single-Sign-On-%28SSO%29#saml-settings