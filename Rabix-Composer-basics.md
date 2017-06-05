# Rabix Composer Basics
## UI Tour

When you open Rabix Composer for the first time you will see the welcome tab, with some tips to help you set up your workspace and get started. The welcome tab is the introductory tab for the tool and workflow editor. You will also see a navigation pane on the left.

Once you have [set up your workspace](##Add a local workspace) the My Projects tab of the navigation pane shows the tools, workflows and other files in your local workspace. If you have [connected a platform account](##Connect a platform account), the My Projects tab also shows the tools and workflows in your platform projects, and the Public Apps tab shows the public tools and workflows on the platform.

When # Getting started
## System Requirements
Rabix runs on the following environments:
Mac OS, version 10.9 and above
Ubuntu Linux, version 12.04 and above.
Windows 7, 8 and 10.
## Installing Rabix Composer
Download the [latest release of Rabix Composer](https://github.com/rabix/cottontail-frontend/releases)
Once the download has completed, unpack the downloaded archive.
## Setting up Rabix Composer
Before you can use Rabix Composer, you must either [add a local workspace](#Adding a local workspace) or [connect a platform account](#Connecting a platform account), or both. Your local workspace is where you create and store your local apps and data files. Your platform account connection allows you to access and edit apps from your platform projects, and also to access public apps from the platform.
## Adding a local workspace
In the Rabix Composer left-hand navigation pane, click Open a project. In the Open a project dialog, select the Local option, then click Select a folder.
Navigate to the folder you want to add as your workspace, using single clicks only (take care not to double click until you reach the folder you want to add, as if you double click on a folder you will add it to your workspace it, rather than expand it). Then click Add to workspace and Done. The folder you have selected is added as a local workspace. If you do add a higher level folder by mistake, you can right-click it and select Remove from Workspace.  Could we change the double click behaviour to be the same as single click? That’s the standard behaviour in Finder. Then I wouldn’t need to add this warning in the documentation :-) https://sbgdev.atlassian.net/browse/RC-324

Now you can create apps in your local workspace and edit them using the Rabix Composer tool and workflow editors. You can also select an app from this area and drag and drop it into a workflow.
## Connecting a platform account
Before connecting a platform account to Rabix Composer, you will need:

A user account on either the Seven Bridges Platform, CGC or Cavatica, and at least one project associated with that account. If you don’t already have a platform account, you can [create a free account on the CGC] (https://cgc-accounts.sbgenomics.com/auth/register/) (select the option to [register with an email and password](# http://docs.cancergenomicscloud.org/docs/sign-up-for-the-cgc#section--register-for-the-cgc-if-you-do-not-have-an-era-commons-account-), not the eRA Commons option) then [create a project] (http://docs.cancergenomicscloud.org/docs/create-a-project) in that account.

Note that CGC accounts are intended for academic users. If you like what you see, and want to continue using the functionality on the CGC platform for ongoing commercial purposes, you can [contact Seven Bridges Genomics] (#https://www.sevenbridges.com/contact/) and discuss a paid-for account on the Seven Bridges Platform.

A valid platform authentication token for your platform ([Seven Bridges](# http://docs.sevenbridges.com/docs/get-your-authentication-token), [CGC](# http://docs.cancergenomicscloud.org/docs/get-your-authentication-token) or [Cavatica](# http://docs.cavatica.org/docs/get-your-authentication-token))

To connect a platform account:
In Rabix Composer, click the Settings icon , then Add an Account. Enter the first part of the platform URL (for the Seven Bridges Platform this is https://igor.sbgenomics.com, for the CGC it is https://cgc.sbgenomics.com), and for Cavatica, it is https://pgc-accounts.sbgenomics.com) and your platform authentication token. Click Apply Changes. You can now close the Settings tab.
In the Rabix Composer left-hand navigation pane, click Open a project (this is also available in the Welcome tab if it is shown). In the Open a project dialog, select the Platform option, then click in the Add projects to the workspace field to see a list of platform projects you are able to access.
Select each project you want to add to your workspace. You will need to add at least one project in order to follow the tutorials here. When you are finished, click Done. The projects you have selected are added to Rabix Composer.

Now you can select My Apps to see and search your platform projects and apps, and Public Apps to see and search the public apps available on the platform. You can click on an app to open it in the appropriate editor. You can also select an app from this area and drag and drop it into a workflow.
you double-click a tool or workflow in the navigation pane, the tool or workflow opens in the Rabix Composer editor. Each tool or workflow opens in a separate tab. Tools open in the [tool editor](#the tool editor), and workflows open in the [workflow editor](#)the workflow editor. Depending on the item that is selected in the editor, you may also see the object inspector on the right of the editor. The object inspector shows you more information about the selected object and allows you to view and set its properties.

## About the workflow editor
The Rabix Composer workflow editor allows you to create and edit workflows, either locally or directly on the platform. When you are ready, you can publish your workflow to the platform from the workflow editor. You can also open platform workflows directly from the workflow editor.

You can see the workflow editor layout [here](#Workflow editor layout) and read about the main features of the workflow editor [here](#The workflow editor).

There are also some tutorials which walk you through the process of creating and running some simple workflows in the workflow editor. You can learn how to:
[create and execute a workflow on the platform](#Rabix Composer tutorial 1: Creating and executing a workflow on the platform)
[create and execute a local workflow](#Rabix Composer tutorial 2: Creating and executing a local workflow)
## About the tool editor
The Rabix Composer tool editor allows you to describe command line tools in CWL so they can be run as apps or used in workflows with other tools and apps. The process of creating a platform tool from a command line tool is often called wrapping the tool.

Like the workflow editor, the tool editor allows you to create tools locally or directly on the platform. When you are ready, you can publish your tool to the platform from the tool editor. You can also execute platform tools from the tool editor.

You can see the tool editor layout [here](Tool editor layout) and read about the main features of the tool editor [here](#The tool editor).

If you are not familiar with the tool wrapping process, or if you would like a refresher, we recommend you read the [introduction to tool wrapping(# Introduction to tool wrapping) and [the tool wrapping example](# Tool Editor Tutorial 1: Wrapping samtools sort) before using the tool editor to wrap your first tool.
## Saving and publishing apps
When you are satisfied with your app (tool or workflow) you can click the Save icon  at the top right of the editor to save it.

You can also:
Click  to publish the app to a platform project (local apps only)
Click  to view the app on the platform (platform apps only). From there, you can run the app, and, for CWL sbg:draft-2 apps only, also edit them.
Click Revision to view the revision history of the app (platform apps only).
## Testing apps
If you created your app locally you can test it locally using [Rabix Executor](xxxx) or another CWL executor (see [the tutorial on creating and executing a local workflow](#Rabix Composer tutorial 2: Creating and executing a local workflow) for an example of using Rabix Executor to test a workflow). This is a useful approach while you are developing an app as execution is usually faster, and you will not incur platform computation charges.

When your app is working as expected you can [publish it to the platform](#Saving and publishing apps) directly from the editor. You can also view and run it on the platform from the editor, and (for CWL sbg:draft-2 apps only at this time), edit it on the platform.
## Settings
To open the Settings tab, click .
### Adding a platform account

To add a platform account:
Click Add an Account, and specify the platform URL (for the Seven Bridges Platform the URL is https://igor.sbgenomics.com, for the CGC, the URL is https://cgc.sbgenomics.com) and your [platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token)).
Click Apply Changes. You will see a folder for the platform in the navigation pane. You can now open existing projects and add and edit apps in those projects.
