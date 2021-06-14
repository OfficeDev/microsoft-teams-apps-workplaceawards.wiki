# How to choose the deployment procedure appropriate for your configuration?

>  **Note** : This guide is intended for customers requiring the deployment of Workplace Awards of Office 365 Government Community Cloud (aka GCC) only - The standard deployment for Azure AD Commercial tenant is located [here](https://github.com/OfficeDev/microsoft-teams-apps-workplaceawards/wiki/Deployment-Guide)

Microsoft provides different cloud offering across Office 365, Azure or the Power Platform to meet customers compliance and regulation requirements. While the global Office 365 and Azure flavors, referred as “Commercial” cloud, are the default and most used environments, customers can choose other alternatives that we’ll refer as Microsoft Cloud for Government.

Microsoft Cloud for Government provides a comprehensive cloud platform designed expressly for U.S. Federal, State, and Local Governments to meet the U.S. Government’s thorough security and compliance regulations. Microsoft Cloud for Government meets the standards of many government agencies, including FedRAMP, HIPAA, and CJIS, to name a few.

Depending on the cloud offerings that are used, there are differences to consider in terms of service availability and URLs to access and manage those services. Here is a global representation of these different configuration across Office 365, Azure and Power Platform for Commercial and US Gov cloud offerings.

[[/Images/GCCHigh1.png|GCCHigh1]]

If you need more information on these offerings for US Sovereign Cloud, please refer to the following article - https://aka.ms/AA632wo

## Here are the tests to run to identify you current GCC setup :

### Check 1 - Identify your Office 365 configuration.
- From a web browser, go to https://gettenantpartitionweb.azurewebsites.net/
- Enter the name of your Azure AD tenant – e.g. contoso.onmicrosoft.com.
- Press “Lookup tenant” and check the results.

|Lookup Results|Mapping|
|-----------|---------|
|Azure AD Instance: Azure AD Global, Tenant Scope: Not applicable |O365 Commercial|
|Azure AD Instance: Azure AD Global, Tenant Scope: GCC (Moderate)|O365 GCC|
|Azure AD Instance: Azure AD Government, Tenant Scope: GCC High|O365 GCC-H|

Save this value as the result for Check 1

### Check 2a - Identify your Azure configuration (for templates based on Azure resources only)
There are only two options here based on the URL used to access the Azure portal and deploy your resources.

|Azure portal URL|Mapping|
|-----------|---------|
|https://portal.azure.com|Azure Commercial|
|https://portal.azure.us|Azure Government|

Save this value as the result for Check 2a
More info on Azure services and URL patterns for Commercial vs Gov clouds
[Compare Azure Government and global Azure - Azure Government | Microsoft Docs](https://docs.microsoft.com/en-us/azure/azure-government/compare-azure-government-global-azure)

### Check 2b - Identify your Power Platform configuration (for templates based on Power Platform only)
Here are the URL patterns for Power Platform to determine the cloud environment.

|Power App portal URL|Mapping|
|-----------|---------|
|https://*.powerapps.com|Power App Commercial|
|https://*.gov.powerapps.us|Power App GCC|
|https://*.high.powerapps.us|Power App GCC-H|
|Not supported|Power App DoD|

Save this value as the result for Check 2b
More info on Power Platform services and URL patterns for Commercial vs Gov clouds
[Microsoft Power Apps US Government - Power Platform | Microsoft Docs](https://docs.microsoft.com/en-us/power-platform/admin/powerapps-us-government)

### Check 3 - Are you running in multi or single-tenancy mode (for templates based on Azure resources only)?

This question is to determine if your Azure subscription is linked to the same Azure AD as the one where your Office 365 users are deployed.
If you use the same domain to access the Azure portal than your O365 services, the answer is **single-tenancy**.
e.g. you use your O365 credentials to access the Azure portal.
Otherwise, the answer is **multi-tenancy**.
e.g. you have different email addresses or use different Azure AD to access O365 and the Azure.
Based on these different checks, you can determine your configuration and which deployment model to use.
Save this value as the result for Check 3

## Your Microsoft Teams app templates is based on Azure resources.

|Check 1|Check 2a|Check 3|Supported|Deployment scenario|
|-----------|---------|-----------|---------|-----------
|O365 Commercial|Azure Commercial|Single|Yes|Standard|
|O365 Commercial|Azure Commercial|Multi|Yes|Standard (1)|
|O365 GCC|Azure Commercial|Single|Yes|Standard (2)|
|O365 GCC|Azure Commercial|Multi|Yes|Standard (1) (2)|
|O365 GCC|Azure Government|Single|Not Supported|Not Available (3)|
|O365 GCC|Azure Government|Multi|Yes|Hybrid|
|O365 GCC-H/DoD|Any|Any|Not Supported|Not Available (4)|

1.  Use the standard deployment procedure – Pay attention to the tenantID provided in the input parameters of the ARM template: you should change the default value (the Azure AD linked to your Azure subscription) to the Azure AD tenantID where your O365 users and services are located.
2. Use the standard deployment procedure – Microsoft Teams admin portal for GCC now supports “Manage Apps” as well as “App setup policies” – Also, Teams for GCC now supports “Message Extensions” so there is nothing specific to do to deploy on O365 GCC compared to O365 Commercial with Azure Commercial.
3. By design, O365 GCC and Azure Gov are connected to different Azure AD tenants – It’s not possible to be in a single tenant configuration with this setup.
4. Most the Microsoft App templates rely on the Azure Bot Service to enable bot / Message Extensions in Teams. Microsoft Teams channel is not yet enabled for Azure Bot Service on Azure Government.

Before deploying a Teams app template to your Azure Government subscription, make sure that all the required services and pre-requisites are met. This means that the list of required Azure services are available and registered on the targeted region. This page explains how to verify that a resource provider is available and how to register it for your subscription -
[Resource providers and resource types - Azure Resource Manager | Microsoft Docs](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types)

## Your Microsoft Teams app templates is based on Power Platform.

|Check 1|Check 2b|Supported|Deployment scenario|
|-----------|---------|-----------|---------
|O365 Commercial|Power Platform Commercial|Yes|Standard
|O365 GCC|Power Platform GCC|Yes|Standard (5) (6)
|O365 GCC-H|Power Platform GCC-H|Yes|Standard (5) (6)
|O365 DoD|Power Platform DoD|Not Supported|Not Available (7)
  
5. Use the standard deployment procedure – Depending on the pre-requisites and services used on the Power Platform, some Teams app template may not be available for O365 GCC/GCC-H. A complete list of O365 and Power Platform services available on Office 365 Gov and service plan is available here -
[Office 365 US Government - Service Descriptions | Microsoft Docs](https://docs.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/office-365-us-government/office-365-us-government)
6. For Teams app templates that require Dataverse for Teams in GCC/GCC-H, you will need an additional stand-alone license for Power Apps. This is a current limit.
7. Power Platform is not available on O365 DoD and is therefore out of scope.

# What is “hybrid deployment”?

In this setup, the Office 365 users and Microsoft Teams service are hosted in a different Azure AD tenant as the Azure resources. Also, both O365 and Azure use a Government Cloud:

- Office 365 with a GCC Azure AD tenant
- Azure Government (https://portal.azure.us) associated to its GCC-H Azure AD tenant

To register a bot as an application in Microsoft Teams, the bot needs to be registered on the Azure Bot Service. This Azure Bot Service also needs to be deployed on an Azure subscription that is linked to the Azure AD tenant where your O365 users and Microsoft Teams service are. This is what we call the hybrid deployment.
Here is a high-level representation for the hybrid deployment.

[[/Images/GCCHigh2.png|GCCHigh2]]

The hybrid deployment guide considers these multiple Azure subscriptions and Azure AD tenant. It also details the sequence and order of deployment of these resources.

**Note** : Azure Bot Service is only here to register your application as a bot in your Microsoft Teams environment. It is also used to activate SSO when needed, using the same Azure AD tenant where your O365 users are. There is no conversation data or attachments that transit via the Azure Bot Service deployed on Azure Commercial: all communications are in direct transit (https) between your Microsoft Teams service in GCC and the application bot hosted on Azure Government.
  
# Deployment in O365 GCC tenant and Azure Commercial subscription

For O365 GCC deployment and Azure Commercial, the same [deployment guide](https://github.com/OfficeDev/microsoft-teams-apps-workplaceawards/wiki/Deployment-Guide) (available on Workplace Awards GitHub repo) can be followed. Use O365 GCC tenant for App registration (Step 1 in deployment guide) and Azure commercial subscription for ARM deployment (Step 2 in deployment guide). Make sure tenant Id of O365 GCC tenant is added during ARM deployment.

# Deployment in O365 GCC tenant and Azure Government subscription

For hybrid deployment, follow these deployment guide steps.

# Prerequisites

To begin, you will need:
- An Azure Government subscription where you can create the following resources:
	- App Service
	- App Service plan
	- Azure Storage account
	- Azure Search service
	- Application Insights
- An Azure Commercial subscription where you can create Bot Channels Registration
- A copy of the Workplace Awards app GitHub [repo](https://github.com/OfficeDev/microsoft-teams-apps-workplaceawards)

# Deployment Steps for hybrid mode

## Step 1: Register Azure AD applications

Register one Azure AD application in directory where the Team's users are homed (Office 365 GCC + Azure Commercial): for the bot and tab app authentication.
1. Log in to the Azure Portal for your subscription, and go to the "App registrations" blade [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps).
Verify that you are on the same Azure AD tenant than your O365 users and where Microsoft Teams is deployed.
2. Click on "New registration", and create an Azure AD application.
3. **Name**: The name of your Teams app - if you are following the template for a default deployment, we recommend "Workplace Awards".
4. **Supported account types**: Select "Accounts in any organizational directory"
5. Leave the "Redirect URL" field blank.

[[/Images/multitenant_app_creation.PNG|Multi tenant selection in app registration portal]]

6. Click on the "Register" button.
7. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID** and **Directory (tenant) ID**. We will need it later. Verify that the "Supported account types" is set to **Multiple organizations**.

[[/Images/MultitenantAppOverview.PNG| App registration overview page]]

8. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret and select Expires time as per your need. Click "Add".

[[/Images/multitenant_app_secret.PNG| App registration secret overview page]]

9. Once the client secret is created, copy its **Value**, please take a note of the secret as it will be required later.

At this point you have 3 unique values:
- Application (client) ID which will be later used during ARM deployment as Bot Client id and in manifest files as `<<botid>>`
- Client secret for the bot which will be later used during ARM deployment as Bot Client secret
- Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.

## Step 2: Deploy bot to your Azure Commercial subscription

1. Click on the "Deploy to Azure" button below.

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-workplaceawards%2Fmaster%2FDeployment%2FGCC%2Fbotazuredeploy.json)

2. When prompted, log in to your **Azure Commercial subscription**.
3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.
4. Select a subscription and resource group.
- We recommend creating a new resource group.
- The resource group location MUST be in a data center that supports Application Insights.
5. Enter a "Base Resource Name", which the template uses to generate names for the other resources.
- The app service name `[Base Resource Name]`, must be available. For example, if you select `contosoworkplaceawards` as the base name, the name `contosoworkplaceawards` must be available (not taken); otherwise, the deployment will fail with a Conflict error.
- Note the base resource name that you selected. We will need it later.
6. Fill in the various IDs in the template:
* **Bot Client ID**: The application (client) ID registered in Step 1.
Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.
7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.
8. Click on "Review+Create" to start the deployment. It will validate the parameters provided in the template. Once the validation is passed, click on create to start the deployment.

[[/Images/Validationpassed.png|Deploy to Azure]]

9. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take up to 5 minutes for the deployment to finish.
10. Search for Bot Service created by ARM template. Name of Bot Service will be base resource name which was provided earlier.
11. Click on Channels in Settings section of Bot Services and click on "Edit" button for Microsoft Teams Channel. Click on Delete Channel. 
12. Once deleted, click on "Configure Microsoft Teams Channel" icon inside "Add a featured Channel". Select "Microsoft Teams for Government" and click on Save.

[[/Images/BotChannelGovernment.PNG|Add channel to bot]]

## Step 3: Deploy remaining resources to your Azure Government subscription

1. Click on the "Deploy to Azure" button below.

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-workplaceawards%2Fmaster%2FDeployment%2FGCC%2Fotherresourcesazuredeploy.json)

2. When prompted, log in to your **Azure Government subscription**.
3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.
4. Select a subscription and resource group.
- We recommend creating a new resource group.
- The Resource group location MUST be in a datacenter that supports: Application Insights, Storage Account, Search service.
5. Enter and reuse **the same Base Resource Name**, that you gave for bots deployment in your Azure commercial.
- The app service names `[Base Resource Name]`, must be available. For example, if you select `contosoworkplaceawards` as the base name, the names `contosoworkplaceawards` must be available (not taken); otherwise, the deployment will fail with a Conflict error.
6. Fill in the various IDs in the template:
- **Bot Client ID**: The application (client) ID registered in Step 1.
- **Bot Client Secret**: The client secret registered in Step 1.
- **Tenant ID**: The tenant ID registered in Step 1. If your Microsoft Teams tenant is same as Azure subscription tenant, then we would recommend to keep the default values.
- **Bot App Insights Key**: Navigate to App Insights created during Azure commercial deployment. Under left menu, select **Properties** under **Configure**. Copy the instrumentation key.

[[/Images/InstrumentationKey.PNG|Instrumentation Key]]

Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

7. If you wish to change the Git repo Url from the defaults, modify the corresponding template parameter.
8. Click on "Review+Create" to start the deployment. It will validate the parameters provided in the template. Once the validation is passed, click on create to start the deployment.

[[/Images/Validationpassed.png|Deploy to Azure]]
9. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 20 minutes for the deployment to finish.

## Step 4: Set up authentication for the app

1. Go back to the "App Registrations" page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)
2. Enter the Bot client id created in Step 1 under Owned applications search box.
3. Click on the application (this should be the same application registered in step 1)
4. Under left menu, select **Authentication** under **Manage** section.
5. Select 'Accounts in any organizational directory (Any Azure AD directory - Multitenant)' under Supported account types and click "+Add a platform".
6. On the flyout menu, Select "Web"

[[/Images/RedirectUrlMenu.png|Redirect web URL selection flyout menu]]

7. Add `https://[baseresourcename].azurewebsites.us/signin-simple-end` under Redirect URLs and select the check boxes "Access tokens" and "ID tokens" and then click "Configure" button at the bottom.

[[/Images/Configureweb.png|Set up authentication for the app]]

8. Under left menu, select **Expose an API** under **Manage**.

[[/Images/ExposeAnApiMenu.png|Expose an API menu]]

9. Select the **Set** link to generate the Application ID URI in the form of `api://{BotID}`. Insert your fully qualified domain name (with a forward slash "/" appended to the end) between the double forward slashes and the GUID. The entire ID should have the form of: `api://fully-qualified-domain-name/{BotID}`

- for e.g.: `api://[baseresourcename].azurewebsites.us/c6c1f32b-5e55-4997-881a-753cc1d563b7`.

10. Select the **Add a scope** button. In the panel that opens, enter `access_as_user` as the **Scope name**.
11. Set Who can consent? to "Admins and users"
12. Fill in the fields for configuring the admin and user consent prompts with values that are appropriate for the `access_as_user` scope. Suggestions:
- **Admin consent display name:** Workplace Awards Admin
- **Admin consent description:** Allows Teams to call the app’s web APIs as the current user.
- **User consent display name:** Workplace Awards User
- **User consent description:** Enable Teams to call this app’s APIs with the same rights that you have.
13. Ensure that **State** is set to **Enabled**
14. Select **Add scope**
- Note: The domain part of the **Scope name** displayed just below the text field should automatically match the **Application ID** URI set in the previous step, with `/access_as_user` appended to the end; for example:
- `api://[baseresourcename].azurewebsites.us/c6c1f32b-5e55-4997-881a-753cc1d563b7/access_as_user`
15. In the same page in below section **Authorized client applications**, you identify the applications that you want to authorize to your app’s web application. Each of the following IDs needs to be entered. Click "+Add a client application" and copy-paste the below id and select checkbox "Authorized scopes". Repeat the step for second GUID.
- `1fec8e78-bce4-4aaf-ab1b-5451cc387264` (Teams mobile/desktop application)
- `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` (Teams web application)

16. Under left menu, navigate to **API Permissions**, and make sure to add the follow permissions of Microsoft Graph API > Delegated permissions:
- User.Read (enabled by default)
- email
- offline_access
- openid
- profile

**Note:** The detailed guidelines for registering an application for SSO Microsoft Teams tab can be found [here](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/auth-aad-sso)

## Step 5: Create the Teams app packages

This step covers the Teams application package creation for teams scope and make it ready to install in Teams.
1. Open the `Manifest\manifest.json` file in a text editor.
2. Change the placeholder fields in the manifest to values appropriate for your organization.
- `developer.name` ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
- `developer.websiteUrl`
- `developer.privacyUrl`
- `developer.termsOfUseUrl`
3. Change the `<<botId>>` placeholder to your Azure AD application's ID from above. This is the same GUID that you entered in the template under "Bot Client ID".
4. Replace `<appbaseurl>` placeholder in configurationTabs.configurableUrl with the URL created i.e.'https://[BaseResourceName].azurewebsites.us'. For example if you chose contoso-workplaceawards as BaseResourceName then the appbaseurl will be https://contoso-workplaceawards.azurewebsites.us.
> Note: Please make sure to keep the URL path `/config-tab` as is.
5. In the "validDomains" section, replace the `<<appDomain>>` with your Bot App Service's domain. This will be `[BaseResourceName].azurewebsites.us`. For example if you chose "contosoworkplaceawards" as the BaseResourceName, change the placeholder to `contosoworkplaceawards.azurewebsites.us`.
> Note: Please make sure to not add https:// in valid domains.
6. In the "webApplicationInfo" section, replace the `<<botId>>` with Bot Client ID of the app created in Step 1.
7. Replace `<<ApplicationIdURI>>` with the Application ID URI value of your registered app. This will have a value in a format similar to `api://<<applicationurl>>/<<botId>>`. For example `api://contoso-workplaceawards.azurewebsites.us/19c1102a-fffe-46c4-9a85-016bec13e0ab` where contoso-workplaceawards is the base resource URL used under valid domains and configurable tabs and 19c1102a-fffe-46c4-9a85-016bec13e0ab is the bot client id.
8. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
- Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.

[[/Images/ManifestUI.png|Manifest file in windows explorer]]

## Step 6: Run the apps in Microsoft Teams
1. If your tenant has side loading apps enabled, you can install your app by following the instructions
[here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#load-your-package-into-teams)
2. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install. See [here](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams)
- We recommend using [app permission policies](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies) to restrict access to this app to the members of the experts team.

3. Install the app (the `WorkplaceAwards.zip` package) to your team.

### Troubleshooting

Please see our [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-apps-workplaceawards/wiki/Troubleshooting) page.