This document provides a walkthrough for registering an application with Google Drive and integrating that application with Kumo. This process is necessary to enable Google Drive for use with Kumo.

##Register a Google Drive Application  
1. Browse to https://console.developers.google.com. Login with a Google account.
2. Select **Create Project**.
3. Enter project name and ID. 
 - For the *name* we suggest `Kumo` or `Kumo - <name of your institution>` 
 - For the *ID* we suggest `kumo-<institution-name>`
4. Check the Terms of Service box and click **Create**.
5. From the Project Dashboard, click **Enable an API**.
6. *Disable* any API that is enabled by default, including BigQuery API, Google Cloud SQL, Google Cloud Storage, and Google Cloud Storage JSON API.
7. Locate the Drive API entry and click **Off**, then click **Enable**.
8. From the left-side navigation menu, click **API Access**.
9. Click **Create an OAuth 2.0 client ID...**. A modal dialog will pop up.
10. Under *Branding Information*: 
 - Set the *Product Name* to your application name from step 4.
 - Set the *Homepage URL* to `https://YOUR_KUMO_DOMAIN`
 - Optional: Set *Logo* to your school’s logo.
11. Click **Next** to continue.
12. Under *Client ID Settings*, select **Web Application**. 
13. Under *Your Site or Hostname*, click the **(more options)** link.
14. Set the Authorized Redirect URIs to `https://YOUR_KUMO_DOMAIN/OAuth2/Authorize/GoogleDrive`.
15. Set the Authorized Javascript Origins to `https://YOUR_KUMO_DOMAIN`.
16. Click **Create Client ID**.

##Integrate your Google Drive Application with Kumo  
16. In a separate tab, browse to the Admin section of Kumo.
17. Select `Google Drive` from the storage options dropdown and click **Add**.
18. From the Client ID for Web application section of your Google Drive application, copy the following values to Kumo’s Google Drive configuration:  
 - *Client ID* to *API Key*  
 - *Client Secret* to *API Secret*  
19. Click **Save** to update your Kumo settings for Google Drive.