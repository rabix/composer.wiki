## System Requirements

Rabix runs on the following environments:

* Mac OS, version 10.9 and above
* Ubuntu Linux, version 12.04 and above.
* Windows 7, 8 and 10.

## Installing Rabix Composer

1. Download the [latest release of Rabix Composer (project Cottontail)](https://github.com/rabix/cottontail-frontend/releases). **Note**: for the Beta release, contact adrian.sharma@sbgenomics.com.
2. Once the download has completed, unpack the downloaded archive.

## Setting up Rabix Composer

Before you can use Rabix Composer, you must either [add a local workspace](#adding-a-local-workspace) or [connect a platform account](#connecting-a-platform-account), or both. Your local workspace is where you create and store your local apps and data files. Your Platform account connection allows you to access and edit apps from your Platform projects, and also to access public apps from the Platform.

## Adding a local workspace

1. In the Rabix Composer left-hand navigation pane, click **Open a project**. In the **Open a project dialog**, select the **Local** option, then click **Select a folder**.
1. Navigate to the folder you want to add as your workspace, _using single clicks only_ (take care not to double click until you reach the folder you want to add, as if you double click on a folder you will add it to your workspace, rather than expand it). Then click **Add to workspace** and **Done**. The folder you have selected is added as a local workspace. If you do add a higher level folder by mistake, you can right-click it and select **Remove from Workspace**.  

Now you can create apps in your local workspace and edit them using the Rabix Composer tool and workflow editors. You can also select an app from this area and drag and drop it into a workflow.

## Connecting a Platform account

Before connecting a Platform account to Rabix Composer, you will need:

* A user account on either the Seven Bridges Platform, CGC or Cavatica, and at least one project associated with that account. If you don’t already have a Platform account, you can [register for a free account on the CGC] (https://cgc-accounts.sbgenomics.com/auth/register/) (select the option to [register with an email and password](http://docs.cancergenomicscloud.org/docs/sign-up-for-the-cgc#section--register-for-the-cgc-if-you-do-not-have-an-era-commons-account-), not the eRA Commons option) then [create a project] (http://docs.cancergenomicscloud.org/docs/create-a-project) in that account.

    Note that CGC accounts are intended for academic users. If you like what you see, and want to continue using the functionality on the CGC Platform for ongoing commercial purposes, you can [contact Seven Bridges Genomics] (https://www.sevenbridges.com/contact/) and discuss a paid-for account on the Seven Bridges Platform.

* A valid Platform authentication token for your Platform ([Seven Bridges](http://docs.sevenbridges.com/docs/get-your-authentication-token), [CGC](http://docs.cancergenomicscloud.org/docs/get-your-authentication-token) or [Cavatica](http://docs.cavatica.org/docs/get-your-authentication-token))

To connect a Platform account:

1. In Rabix Composer, click the **Settings** icon ![Settings icon](Images/Settings.png), then **Add an Account**. Enter the first part of the Platform URL. For the Seven Bridges Platform ths URL is **https://igor.sbgenomics.com**, for the CGC it's **https://cgc.sbgenomics.com**), and for Cavatica, it's **https://cgc-accounts.sbgenomics.com**. You also need your [Platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token).
1. Click **Apply Changes**. You can now close the **Settings** tab.
1. In the Rabix Composer left-hand navigation pane, click **Open a project** (this is also available in the **Welcome** tab if it is shown). In the **Open a project dialog**, select the **Platform** option, then click in the **Add projects to the workspace** field to see a list of Platform projects you are able to access.
1. Select each project you want to add to your workspace. You will need to add at least one project in order to follow the tutorials here. When you are finished, click **Done**. The projects you have selected are added to Rabix Composer.

Now you can select **My Projects** to see and search your Platform projects and apps, and **Public Apps** to see and search the public apps available on the Platform. You can click on an app to open it in the appropriate editor. You can also select an app from this area and drag and drop it into a workflow.
