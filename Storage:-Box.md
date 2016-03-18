This document provides a walkthrough for registering an application with Box and integrating that application with Kumo. This process is necessary to enable Box for use with Kumo.

##Register a Box Application  
1. Browse to https://box.com/developers/services/edit/ and log in.
2. Select an application name. We suggest `Kumo` or `Kumo - <name of your institution>`
3. Click **Box Content** and then **Create Application** to create the application.
4. Click **Configure your application** to continue.
5. Under *General information* enter a support email address and the address for Kumo at your school.
6. Under *OAuth2 parameters* set the redirect_uri to `https://YOUR_KUMO_DOMAIN/OAuth2/Authorize/Box` 
7. Optional: Under Trademark images of the service provide logos for your school.
8. Scroll to the bottom of the screen and click **Save Application** to finalize your settings.

## Integrate your Box Application with Kumo  
9. In a separate tab, browse to the Admin section of Kumo.
10. Select `Box` from the storage options dropdown and click **Add**.
11. From the OAuth2 parameters, copy the following values to Kumo’s Box configuration:
 - *client_id* to *API Key*
 - *client_secret* to *API Secret*
12. Click *Save* to update your Kumo settings for Box.
