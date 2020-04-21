# Prerequisites
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App service
    * App service plan
    * Bot channels registration
    * Azure storage account
    * Application Insights
* OneDrive should be enabled for users on the tenant. (Bot works with user's personal OneDrive, users must have OneDrive license)

# Step 1: Register Azure AD applications
## Bot App
Register Azure AD application in your tenant's directory for the bot.

1. Log in to the Azure Portal for your subscription, and go to the "App registrations" blade [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps).

2. Click on "New registration", and create an Azure AD application.
    1. **Name**: The name of your Teams app - if you are following the template for a default deployment, we recommend "Teams History Bot".
    2. **Supported account types**: Select "Accounts in any organizational directory"
    3. Leave the "Redirect URI" field blank.

    ![Azure AD app registration page](./.attachments/multitenant_app_creation-41ddbcb7-ac03-4840-81da-87dd96141703.png)

3. Click on the "Register" button.

4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. Verify that the "Supported account types" is set to **Multiple organizations**.

5. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret and select an expiry time. Click "Add".

    ![Azure AD app overview page](./.attachments/multitenant_app_secret-c1c92b9a-fb7e-4d6f-8da5-11b6d014e683.png)

6. Once the client secret is created, copy its **Value**; we will need it later.

##Bot Graph API App
Register another Azure AD application in your tenant's directory for a bot service to access Graph API. Bot uses a [**Graph API**](https://docs.microsoft.com/en-us/graph/use-the-api) for messages extraction.


1. Go back to “App registrations”, then repeat steps 2-3 to create another Azure AD application for the configuration app. 
    1. **Name**: The name of your configuration app. We advise appending "GraphAPI" to the name of this app; for example, "Teams History Bot GraphAPI".
    2. **Supported account types**: Select "Account in this organizational directory only"
    3. For the **Redirect URI**
       * Select **Web**.
       * Set the URL to `https://token.botframework.com/.auth/web/redirect`.

2. Repeat steps 4-6 for the new app.
3. In the navigation pane, click **API permissions** to open the **API permissions** panel. It is a best practice to explicitly set the API permissions for the app.
   1. Click **Add a permission** to show the **Request API permissions** pane.
   2. Select  **Microsoft Graph**.
   3. Choose **Delegated permissions** and make sure the permissions you need are selected. This sample requires theses permissions.
      > Any permission marked as **ADMIN CONSENT REQUIRED** will require both a user and a tenant admin to login, so for your bot tend to stay away from these.

      - openid
      - profile
      - User.Read
      - ChannelMessage.Read.All
           > For extracting channel history
      - Chat.Read
           > For extracting chat history
      - Files.Read.All
           > For extracting images in the chat history
      - Files.ReadWrite
           > For uploading history reports to user's OneDrive

   4. Click **Add permissions**. (The first time a user accesses this app through the bot, they will need to grant consent.)
   5. Grant Admin consent for all accounts in the tenant.

![Azure AD app permissions](./.attachments/admin_consent-f35f101f-0b00-4325-9699-15c822662daf.png)


## At this point you have 5 unique values:
* Application (client) ID for the bot app
* Client secret for the bot app
* Application (client) ID for the GraphAPI bot app
* Client secret for the GraphAPI bot app
* Directory (tenant) ID, which is the same for both apps

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.


# Step 2: Deploy to your Azure subscription
1. Click on the "Deploy to Azure" button below.
  
**After pushing to public Git repo, update link to the /Deploy/azureDeploy.json file link. Should be : https://portal.azure.com/#create/Microsoft.Template/uri/[Encoded link to json file]**

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](#)

2. When prompted, log in to your Azure subscription.

3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.

![Azure Template](./.attachments/template-d0e26364-8181-4650-bd13-8eba986ff8f3.png)

4. Select a subscription and resource group.
   * We recommend creating a new resource group.
   * The resource group location MUST be in a datacenter that supports: Application Insights, Azure Bot Sevice, App Service; For an up-to-date list, click [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=app-service,bot-service,monitor), and select a region where the following services are available.

5. Enter a "Base Resource Name", which the template uses to generate names for the other resources.
   * The app service name `[Base Resource Name]` must be available. For example, if you select `contosohistorybot` as the base name, the name `contosohistorybot`, must be available (not taken); otherwise, the deployment will fail with a Conflict error.
   * Remember the base resource name that you selected. We will need it later.

6. Fill in the various IDs in the template:
    1. **Bot Client ID**: The application (client) ID of the Microsoft Teams Bot app
    2. **Bot Client Secret**: The client secret of the Microsoft Teams Bot app
    3. **Tenant Id**: The tenant ID above

    Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.

8. If you wish to change Sku, Plan size and location from the defaults, modify the corresponding template parameters.

9. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page.

9. Click on "Purchase" to start the deployment.

10. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 10 minutes for the deployment to finish.

11. Once the deployment has finished, you would be directed to a page that has the following fields:
    * botId - This is the Microsoft Application ID for the Teams History bot.
    * appDomain - This is the base domain for the Teams History Bot.
    * graphAdAppconnectionStringName - This is the OAuth connection string name for the bot app.




# Step 3. Configure bot - Register your Graph API Azure AD application with your bot
You can read about bot settings [here](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-manage-settings?view=azure-bot-service-3.0).
The next step is to register with your bot the Graph API Azure AD application that you just created.
1. Navigate to your bot's Web App Bot on the [Azure Portal](http://portal.azure.com/).

2. Click **Settings**.

3. Under **OAuth Connection Settings** near the bottom of the page, click **Add Setting**.

![Azure Web App Bot](./.attachments/conn-95df9374-5fee-44cd-93bb-9af37719517f.png)

4. Fill in the form as follows:

    1. For **Name**, enter a name for your connection. It is a name from "graphAdAppconnectionStringName" param in the step 2.11.
    2. For **Service Provider**, select **Azure Active Directory v2**. Once you select this, the Azure AD-specific fields will be displayed.
    3. For **Client id**, enter the application (client) ID that you recorded for your GraphAPI Azure AD application.
    4. For **Client secret**, enter the secret that you created to grant the bot access to the GraphAPI Azure AD app.
    5. For **Tenant ID**, enter the directory (tenant) ID that your recorded earlier for your GraphAPI Azure AD app.

    6. For **Scopes**, enter the names of the permission you chose from application registration:
       `openid profile User.Read Chat.Read Files.ReadWrite.All`.
        > **Scopes** takes a case-sensitive, space-separated list of values.

5. Click **Save**.

# Step 4: Update AppSettings.json 
Open project files and update `appsettings.json` with your newly created Azure Services.
You can find these values in Azure under the **Web-App App Service** > **Configuration**.

```
{
  "TenantId": "<<TenantId>>",
  "MicrosoftAppId": "<<MicrosoftAppId>>",
  "MicrosoftAppPassword": "<<MicrosoftAppPassword>>",
  "ConnectionName": "<<ConnectionName>>",
  "ConnectionStrings": {
    "BlobStorage": "<<BlobStorage Connection String>>"

  },
  "BlobStorageContainerName": "<<BlobStorageContainerName>>",
  "UseCardUpdating": "true",
  "SignInTimeoutSec": "300",
  "ReportFileFormats": "PDF;HTML;TXT",
  "RepotsFolderName": "History bot reports"
}
```

# Step 5: Create the Teams app packages

Create two Teams app packages: one for end-users to install personally, and one to be installed to the experts team.

1. Open the `Manifest\manifest.json` file in a text editor.

2. Change the placeholder fields in the manifest to values appropriate for your organization.
    * `developer.name` ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    * `developer.websiteUrl`
    * `developer.privacyUrl`
    * `developer.termsOfUseUrl`

3. Change the `<<botId>>` placeholder to your Azure AD application's ID from above. This is the same GUID that you entered in the template under "Bot Client ID".

4. In the "validDomains" section, replace the `<<appDomain>>` with your Bot App Service's domain. This will be `[BaseResourceName].azurewebsites.net`. For example if you chose "contosohistorybot" as the base name, change the placeholder to `contosohistorybot.azurewebsites.net`.

5. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `contosohistorybot.zip`.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.  

After configuration you should upload Package in App catalog. How upload package in teams app catalog - [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload).

Now you finished deployment and can use this bot.

[Azure portal]: https://ms.portal.azure.com
[azure-aad-blade]: https://ms.portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Overview
