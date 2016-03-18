This document provides a walkthrough for registering an application with OneDrive for Business (Office365) and integrating that application with Kumo. This process is necessary to enable OneDrive for Business for use with Kumo.

**Please Note**: OneDrive for Business refers to Microsoft's enterprise storage service. You can also integrate with [[OneDrive|Storage%3A-OneDrive]], Microsoft's personal storage service.

## Register a OneDrive for Business Application
1. Browse to the *Admin* section of your Office 365 portal.  
![The Admin area selector in the Office 365 portal](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/1-browse-to-admin-section.png)  
1. Under the Admin item at the bottom of the navigation menu, select **Azure AD**. If you do not have a Windows Azure subscription, you will be prompted to create one. *This Azure AD does not have to integrate with or in any way replace your on-premises Active Directory; it simply affords a link between a 3rd-party application (Kumo) and your Office 365 service.*  
![The Azure AD selector is under the Admin menu](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/2-choose-azure-ad.png)  
1. In your new Azure AD, navigate to the **APPLICATIONS** tab and select **ADD**  
![Adding an application within Azure AD](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/3-add-application.png)  
1. In the popup dialog labeled *What do you want to do?* select **Add an application my organization is developing**.
1. In the following dialog labeled *Tell us about your application* enter the following:  
 - For *Name* enter `Kumo-Office365`  
 - For *Type* select **Web Application and/or Web API**  
1. Click the arrow to continue.
1. In the following dialog labeled *App Properties* enter the following:  
 - For *Sign-On URL* enter `https://<your-kumo-domain>`  
 - For *App ID URI* enter `https://<your-kumo-domain>`  
1. Click the check mark to finish creating the application.
1. In the new *Kumo-Office365* application, select the **CONFIGURE** tab.  
![Screencap of Configuration tab selection](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/4-configure-application.png)  
1. Scroll to the section labeled *Keys*. 
1. From the *Select duration* dropdown, select **2 Years**.  
1. Click **Save** to commit the change. Notice that a Key value is now being displayed. 
![Screencap of Key configuration](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/5-configure-keys.png)  
1. Scroll to the section labeled *Single Sign-On section*.
1. Under *Reply URL* add the value `https://<your-kumo-domain>/OAuth2/Authorize/OneDriveBusiness`
1. Scroll to the section labeled *Permissions to other applications*.
1. Click **Add application**
1. Select **Office 365 SharePoint Online** from the catalog  
1. Delegate the following permissions:  
 - Read and write user files  
 - Read user files  
1. Click **Save** to commit the change.  
![Screencap of access delegation to Sharepoint Online](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/6-delegate-access.png)  

## Integrate your OneDrive for Business Application with Kumo
12. In a separate tab, browse to the Admin section of Kumo.
13. Select `OneDrive for Business` from the storage option dropdown and click **Add Option**.
14. Set the *Service URL* to `https://<your Office365 domain>-my.sharepoint.com`
15. From your Azure application configuration, copy and paste the following values to the Kumo configuration.  
 -  *Azure Client ID* to *API Key*  
 -  *Azure Key* to *API Secret*  
![Screencap showing location of Client ID and Key](https://github.com/indiana-university/kumo/blob/master/img/storage/o365/7-set-client-id-key.png)
16. Click **Save** to update your Kumo settings for OneDrive for Business.

