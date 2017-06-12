[[_TOC_]]

### UI Tour

When you open Rabix Composer for the first time you will see the welcome tab, with some tips to help you set up your workspace and get started. The welcome tab is the introductory tab for the tool and workflow editor. You will also see a navigation pane on the left.

Once you have [added a local  workspace](Getting-started#adding-a-local-workspace) the __My Projects__ tab of the navigation pane shows the tools, workflows and other files in your local workspace. If you have [connected a platform account](Getting-started#connecting-a-platform-account), the __My Projects__ tab also shows the tools and workflows in your platform projects, and the __Public Apps__ tab shows the public tools and workflows on the platform.

When you double-click a tool or workflow in the navigation pane, the tool or workflow opens in the Rabix Composer editor. Each tool or workflow opens in a separate tab. Tools open in the [tool editor](Rabix-Composer-basics#about-the-tool-editor), and workflows open in the [workflow editor](Rabix-Composer-basics#about-the-workflow-editor). Depending on the item that is selected in the editor, you may also see the object inspector on the right of the editor. The object inspector shows you more information about the selected object and allows you to view and set its properties.

### About the workflow editor
The Rabix Composer workflow editor allows you to create and edit workflows, either locally or directly on the platform. When you are ready, you can publish your workflow to the platform from the workflow editor. You can also open platform workflows directly from the workflow editor.

You can see the workflow editor layout [here](The-workflow-editor#workflow-editor-layout and read about the main features of the workflow editor [here](#The workflow editor).

There are also some tutorials which walk you through the process of creating and running some simple workflows in the workflow editor. You can learn how to:
[create and execute a workflow on the platform](#Rabix Composer tutorial 1: Creating and executing a workflow on the platform)
[create and execute a local workflow](#Rabix Composer tutorial 2: Creating and executing a local workflow)

### About the tool editor
The Rabix Composer tool editor allows you to describe command line tools in CWL so they can be run as apps or used in workflows with other tools and apps. The process of creating a platform tool from a command line tool is often called wrapping the tool.

Like the workflow editor, the tool editor allows you to create tools locally or directly on the platform. When you are ready, you can publish your tool to the platform from the tool editor. You can also execute platform tools from the tool editor.

You can see the tool editor layout [here](Tool editor layout) and read about the main features of the tool editor [here](#The tool editor).

If you are not familiar with the tool wrapping process, or if you would like a refresher, we recommend you read the [introduction to tool wrapping(# Introduction to tool wrapping) and [the tool wrapping example](# Tool Editor Tutorial 1: Wrapping samtools sort) before using the tool editor to wrap your first tool.

### Saving and publishing apps
When you are satisfied with your app (tool or workflow) you can click the Save icon  at the top right of the editor to save it.

You can also:
Click  to publish the app to a platform project (local apps only)
Click  to view the app on the platform (platform apps only). From there, you can run the app, and, for CWL sbg:draft-2 apps only, also edit them.
Click Revision to view the revision history of the app (platform apps only).

### Testing apps
If you created your app locally you can test it locally using [Rabix Executor](xxxx) or another CWL executor (see [the tutorial on creating and executing a local workflow](#Rabix Composer tutorial 2: Creating and executing a local workflow) for an example of using Rabix Executor to test a workflow). This is a useful approach while you are developing an app as execution is usually faster, and you will not incur platform computation charges.

When your app is working as expected you can [publish it to the platform](#Saving and publishing apps) directly from the editor. You can also view and run it on the platform from the editor, and (for CWL sbg:draft-2 apps only at this time), edit it on the platform.

### Settings
To open the Settings tab, click .

#### Adding a platform account

To add a platform account:
Click Add an Account, and specify the platform URL (for the Seven Bridges Platform the URL is https://igor.sbgenomics.com, for the CGC, the URL is https://cgc.sbgenomics.com) and your [platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token)).
Click Apply Changes. You will see a folder for the platform in the navigation pane. You can now open existing projects and add and edit apps in those projects.
