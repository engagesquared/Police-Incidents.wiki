

# Prerequisites
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App Service - hosts PoliceIncidents Bot and Tab logic
    * App Service Plan - hosts App services
    * Web App Bot (Bot Channels Registration) - instance of PoliceIncidents Bot registration
    * SQL server, SQL Database - stores application data
    * Application Insights - stores bot’s telemetry and log events
* A MS Teams license
* An O365 tenant admin account for creating AAD apps and granting admin consent for delegated app permissions.
* A Teams admin account for installing the bot to your tenant.
* Computer with installed modules:
  * [Azure Az PowerShell](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps) module

- - -

# Terminology

# Deployment Steps

## 1. Register Azure AD applications

Register two Azure AD application in your tenant's directory: one for the bot (`PoliceIncidentsBOT AAD App`), and another for accessing Graph API (`PoliceIncidents AAD App`).

1. Log in to the Azure Portal for your subscription, and go to the [App registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) blade.

1. Click **New registration** to create an Azure AD application.
    - **Name**: Name of your PoliceIncidentsBOT AAD App - if you are following the template for a default deployment, we recommend "PoliceIncidentsBOT App".
    - **Supported account types**: Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)".
    - **Redirect URI**: leave blank.

1. Click **Register** to complete the registration.

1. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID** and **Directory (tenant) ID**, we will need it later.

1. On the side rail in the **Manage** section, navigate to the **"Certificates & secrets"** section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add".

1. Once the client secret is created, copy its **Value**; we will need it later.

1. Go back to "App registrations", then repeat steps 2-6 to create another Azure AD application - PoliceIncidents AAD App with next params:
    - **Name**: Name of your Teams Tab app - if you are following the template for a default deployment, we recommend "PoliceIncidents App".
    - **Supported account types**: Select "Accounts in this organizational directory only".
    - **Redirect URI**: leave it blank.
1. On the side rail in the **Manage** section, click on **API Permissions** to bring up authentication settings.

    1. Click "+ Add a permission" button.
    1. Under Select "Microsoft Graph", then select **Delegated permissions** and check the following permissions,
        * openid
        * profile
        * offline_access
        * User.Read
        * User.Read.All
        * People.Read
        * Tasks.ReadWrite
        * TeamsActivity.Send
        * ChannelMessage.Read.All
        * Files.ReadWrite.All

  
    1. Click on **Add Permissions** to commit your changes.
    1. You have to be logged in as the Global Administrator to click on the "Grant admin consent for %tenant-name%" button to grant admin consent, else you can inform your Admin to do the same through the portal.

   Alternatively you may follow the steps below:
   - Prepare link - https://login.microsoftonline.com/common/adminconsent?client_id=%appId%. Replace the `%appId%` with the `Application (client) ID` of PoliceIncidents AAD App (from above).
   - Global Administrator can grant consent using the link above.


At this point you should have the following 5 values:
    1. Application (client) ID for PoliceIncidentsBOT AAD App.
    2. Client secret value for PoliceIncidentsBOT AAD App
    3. Directory (tenant) ID.
    4. Application (client) Id for PoliceIncidents AAD App.
    5. Client secret for the PoliceIncidents AAD App.

    We recommend that you save the values, we will need them later.


## 2. Deploy to your Azure subscription
1. Log in to the Azure Portal for your subscription, and go to the [New Resource Group](https://portal.azure.com/#create/Microsoft.ResourceGroup) page.
1. Create a new resource group for PoliceIncidents resources.
1. Copy [Deployment](https://dev.azure.com/engagesq/_git/SLATE%20-%20Police%20Incidents?path=%2FDeployment) folder on the computer where Azure AZ PowerShell module is installed.
1. Add PoliceIncidents.Bot.zip and PoliceIncidents.Tab.zip files from latest [build pipeline output](https://dev.azure.com/engagesq/SLATE%20-%20Police%20Incidents/_build?definitionId=210), if they are not in the folder.
1. Open PowerShell console and change current directory to "Deployment" folder:
`cd "<path to the deployment folder>"`
1. Open azure-parameters.json file and update all parameters values.

|Param Name| Description |
|--|--|
| baseResourceName | Base name part for solution related resources. "PoliceIncidents" by default |
| botAppId | PoliceIncidentsBOT AAD App ID |
| botAppSecret | PoliceIncidentsBOT AAD App secret |
| tabAppId | PoliceIncidents AAD App ID |
| tabAppSecret | PoliceIncidents AAD App secret|
| tabManifestAppId | Tab manifest app id. If the value is empty, you can find this value in `manifest-tab.json` file. |
| tenantId | Id of the tenant |
| planId | Id of your plan which you will you use for current app in Planner. |
| dbAdministratorLogin | SQL Server admin login name. Your login name must not contain a SQL Identifier or a typical system name (like admin, administrator, sa, root, dbmanager, loginmanager, etc.) or a built-in database user or role (like dbo, guest, public, etc.). Your login name must not include non-alphanumeric characters. Your login name must not start with numbers or symbols. |
| dbAdministratorPassword | SQL Server admin password. Your password must be 8-128 characters in length, must contain characters from three of the following categories – English uppercase letters, English lowercase letters, numbers (0-9), and non-alphanumeric characters (!, $, #, %, etc.). Your password cannot contain all or part of the login name. Part of a login name is defined as three or more consecutive alphanumeric characters. |

1. Run AzureDeployment.ps1 script:
`.\AzureDeployment.ps1 -resourceGroupName "<PoliceIncidents resource group name>" -subscriptionId "<PoliceIncidents resource group subscription Id>"`
1. Follow script instructions. Remember, that you need account which can create all Azure resources from Pre-requisites section.
1. Wait until deployment is done.
1. Save App Domain value from script output. You will need it on the next step.
![Screenshot](./.attachments/Screenshot%202021-05-31%20202249-0353cb8d-19f3-4012-a4a7-d792646694c7.png)

## Step 3: Set up authentication

1. Note that you have the `%appId%` (Id for PoliceIncidents AAD App from step 1) and `%appDomain%` (App Domain from step 2) values from the previous steps.

2. Go back to the "App Registrations" page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps).

3. Click on the app you previously created in the application list. Under "Manage", click on "Authentication" to bring up authentication settings.

4. Under "Platform configurations" click on "Add a platform".

5. Select "Web" from the options and now you will see a list of fields to fill in. In the field "Redirect URIs" input the value based on the following:
    -   **Redirect URI**: Enter "%appDomain%/signin-simple-end" for in Redirect URL field e.g.
 [https://%appDomain%/signin-simple-end](https://%appDomain%/signin-simple-end),

6. Under "Implicit grant", check both “**Access tokens**” and "**ID tokens**". Click the "Configure: button to add the platform to the Authentication.

6. Click the "Add URI" link to add in the second URI in the format:
 -   **Redirect URI**: Enter "%appDomain%/signin-oidc" for in Redirect URL field
URL field e.g.
 [https://%appdomain%/signin-oidc](https://%appdomain%/signin-oidc).

8. Click "Save" to commit your changes.

9. Back under "Manage", click on "Expose an API".

10. Click on the "Set" link next to "Application ID URI", and change the value to "`api://%appDomain%/%appId%`" 
e.g. api://%appDomain%/12345678-87e3-46a0-b28d-a202db2a7e86.

11. Click "Save and continue" to commit your changes. The view will direct you to "Add a scope"

12. In the "Add a scope" flyout that appears, enter the following values:

      -   **Scope name:**  access_as_user
      -   **Who can consent?:** Admins and users
      -   **Admin and user consent display name:**  [Provide a display name]
      -   **Admin and user consent description:**  Enter “Allow the application to access on behalf of the signed-in user”.

13. Leave remaining fields as it is and click on "Add scope" to commit your changes.

14. Click "Add a client application", under "Authorized client applications". In the flyout that appears, enter the following values:

     -   **Client ID**: `5e3ce6c0-2b1f-4285-8d4b-75ee78787346`
     -   **Authorized scopes**: Select the scope that ends with `access_as_user` . (There should only be 1 scope in the list.)

15. Click "Add application" to commit your changes.

16. Repeat the previous two steps, but with client ID = `1fec8e78-bce4-4aaf-ab1b-5451cc387264`. After this step you should have **two** client applications (`5e3ce6c0-2b1f-4285-8d4b-75ee78787346` and `1fec8e78-bce4-4aaf-ab1b-5451cc387264`) listed under "Authorized client applications".

## 4. Create the Teams Bot app package

1. Rename the `Manifest\manifest-bot.json` file to `manifest.json`

1. Open the `Manifest\manifest.json` file in a text editor.

1. Change the `<<aad bot id>>` placeholder in the botId setting to be the Application (client) ID of PoliceIncidentsBOT AAD App value - from section 1.

1. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `PoliceIncidentsBOT.zip`.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.

1. Rename back file from step 1.

## 5. Create the Teams Tab app package

1. Rename the `Manifest\manifest-tab.json` file to `manifest.json`

1. Open the `Manifest\manifest.json` file in a text editor.

1. Change the `<<app domain>>` placeholder to be the App Domain value - from section 2. Please note that there are multiple places in the manifest where you will need to update this value.

1. Change the `<<aad app id>>` placeholder to be the Application (client) Id for PoliceIncidents AAD App value - from section 2. Please note that there are multiple places in the manifest where you will need to update this value.

1. Change the `<<tenant root>>` placeholder to be Tenant name. For help with finding your Tenant name, see instructions [here](https://www.bing.com/search?q=azure+find+tenant+name). E.g:msteamspoc.onmicrosoft.com

1. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `PoliceIncidentsTAB.zip`.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.  

## 5. Install apps in Microsoft Teams app catalog for your organization

1. [Upload and publish](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams) PoliceIncidentsBOT.zip and PoliceIncidentsTAB.zip to your tenant's app catalog so that it is available for everyone in your tenant to install.

## 6. Install Tab app
1. Go to the "More added apps" on the left side of Teams
1. Find "Police Incidents Tab" app in the list.
1. Find the down arrow. Click on it and select 'Add to a team' option.
1. Select a target team and click 'Set up a tab'. Click save in a new following dialog.
1. Police Incidents Tab is now added for team.

## 7. Install Bot app to team
1. Go to the "More added apps" on the left side of Teams
1. Find "Police Incidents Bot" app in the list.
1. Find the down arrow. Click on it and select 'Add to a team' option.
1. Select a target team and click 'Set up'.
1. Police Incidents Bot is now added for team. You can access the app in Teams from the left pane.

> Teams Admin can install the app for a group of users using [Teams app setup policises](https://docs.microsoft.com/en-US/microsoftteams/teams-app-setup-policies)
