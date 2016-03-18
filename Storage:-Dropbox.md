This document provides a walkthrough for registering an application with Dropbox and integrating that application with Kumo. This process is necessary to enable Dropbox for use with Kumo.

## Register a Dropbox Application  
1. Browse to https://www.dropbox.com/developers/apps and log in.
2. Click **Create app**
3. You will be prompted to answer several questions:  
 a. Select Dropbox API app;  
 b. then select Files and datastores;  
 c. then select No – my app needs access to files already on Dropbox;  
 d. then select All file types  
4. Select an application name. We suggest `Kumo` or `Kumo - &lt;name of your school&gt;`
5. Click the **Settings** tab 
6. Set the OAuth redirect URI to `https://YOUR_KUMO_DOMAIN/OAuth2/Authorize/Dropbox`
7. Under the Details tab enter the address for Kumo at your school as the App website.
8. Optional: Provide logos for your school in the App icons setting.
9. Click **Save changes**

## Integrate your Dropbox Application with Kumo  
10.	In a separate tab, browse to the Admin section of Kumo.
11.	Select `Dropbox` from the storage options dropdown and click **Add**.
12.	From the Settings tab of your Dropbox application, copy the following values to Kumo’s Dropbox configuration:
 - *App key* to *API Key*
 - *App secret* to *API Secret*
13.	Click **Save** to update your Kumo settings for Dropbox.

## Development vs. Production
Dropbox limits applications in ‘development’ mode to 100 users. This should be sufficient for small-scale pilots and testing. Prior to general Kumo release, you’ll need to apply for ‘production’ status, which removes the user limit. In lieu of letting Dropbox test your app you can create a short video showing them how users will authorize Kumo in the portal and access their files from the desktop.
