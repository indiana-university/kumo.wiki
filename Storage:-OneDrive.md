This document provides a walkthrough for registering an application with OneDrive (previously *SkyDrive*) and integrating that application with Kumo. This process is necessary to enable OneDrive for use with Kumo.

**Please Note**: OneDrive refers to Microsoft's personal storage service. You can also integrate with [[OneDrive for Business (Office365)|Storage%3a-OneDrive-for-Business]], Microsoft's enterprise storage service.

## Register a OneDrive Application
1. Browse to https://account.live.com/developers/applications and log in.
2. Click **Create application**.
3. Select an application name. We suggest `Kumo` or `Kumo - <name of your institution>`
4. Click **I accept** to create the application.
5. Set the Redirect domain to `https://YOUR_KUMO_DOMAIN/OAuth2/Authorize/SkyDrive`
6. Click **Save** to update your settings.
7. Optional:  
 - Browse to the *Basic Information* section from the navigation menu.  
 - Set *Logo* to your school’s logo.  
 - Click **Save** to update your settings.  
10. Browse back to the *API Settings* section from the navigation menu.

## Integrate your OneDrive Application with Kumo
11. In a separate tab, browse to the Admin section of Kumo.
12. Select `OneDrive` from the storage option dropdown and click **Add Option**.
13. Expand the new *OneDrive* option.
14. From the *API Settings* section of your OneDrive application, copy the following values to Kumo’s OneDrive configuration:  
 - *Client ID* to *API Key*  
 - *Client Secret (v1)* to API Secret*  
15. Click **Save** to update your Kumo settings for OneDrive.
