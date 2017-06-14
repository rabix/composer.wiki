[[_TOC_]]

### UI Tour

When you open Rabix Composer for the first time you will see the welcome tab, with some tips to help you set up your workspace and get started. The welcome tab is the introductory tab for the tool and workflow editor. You will also see a navigation pane on the left.

Once you have [added a local workspace](Getting-started#adding-a-local-workspace) the __My Projects__ tab of the navigation pane shows the tools, workflows and other files in your local workspace. If you have [connected a Platform account](Getting-started#connecting-a-platform-account), the __My Projects__ tab also shows the tools and workflows in your Platform projects, and the __Public Apps__ tab shows the public tools and workflows on the Platform.

When you double-click an app (a workflow or tool) in the navigation pane, the app opens in the Rabix Composer editor. Each app opens in a separate tab. Workflows open in the [workflow editor](Rabix-Composer-basics#about-the-workflow-editor) and tools open in the [tool editor](Rabix-Composer-basics#about-the-tool-editor). If you select an object in the editor, you may also see the _object inspector_ on the right hand side. The object inspector shows you more information about the selected object and allows you to view and set its properties.

### About the workflow editor

The Rabix Composer workflow editor allows you to create and edit workflows, either locally or directly on the Platform. When you are ready, you can publish your workflow to the Platform from the workflow editor. You can also open Platform workflows directly from the workflow editor.

You can see the workflow editor layout [here](The-workflow-editor#workflow-editor-layout) and read about the main features [here](The-workflow-editor#using-the-workflow-editor).

There are also some tutorials which walk you through the process of creating and running some simple workflows in the workflow editor. You can learn how to:

* [create and execute a workflow on the Platform](Workflow-editor-tutorial-1)
* [create and execute a local workflow](Workflow-editor-tutorial-2)

### About the tool editor

The Rabix Composer tool editor allows you to describe command line tools in CWL so they can be run as apps or used in workflows with other tools and apps. The process of creating a Platform tool from a command line tool is often called _wrapping the tool_.

Like the workflow editor, the tool editor allows you to create tools locally or directly on the Platform. When you are ready, you can publish your tool to the Platform from the tool editor. You can also execute Platform tools from the tool editor.

You can see the tool editor layout [here](The-tool-editor#tool-editor-layout) and read about the main features of the tool editor [here](The-tool-editor#using-the-tool-editor).

If you are not familiar with the tool wrapping process, or if you would like a refresher, we recommend you read the [introduction to tool wrapping](Introduction-to-tool-wrapping) then follow this simple [tool editor tutorial](Tool editor tutorial 1) before using the tool editor to wrap your first tool.

### Saving and publishing apps

When you are satisfied with your app (tool or workflow) you can click the __Save__ icon ![Save icon](Images/Save.png) at the top right of the editor to save it.

You can also:

* Click the __Publish to Platform__ icon ![Publish to Platform icon](Images/Publish-to-platform.png) to publish the app to a Platform project (local apps only)
* Click the __Open on Platform__ icon ![Open on Platform icon](Images/Open-on-platform.png) to view the app on the Platform (Platform apps only). From there, you can run the app, and, for CWL sbg:draft-2 apps only, also edit them.
* Click __Revision__ to view the revision history of the app (Platform apps only).

### Testing apps

If you created your app locally you can test it locally using [Rabix Executor](https://github.com/rabix/bunny)) or another CWL executor (see [the tutorial on creating and executing a local workflow](Workflow-editor-tutorial-2) for an example of using Rabix Executor to test a workflow).

If you are a Platform user, this is a useful approach while you are developing an app, as execution is usually faster, and you will not incur Platform computation charges. Then, when your app is working as expected you can [publish it](#saving-and-publishing-apps) to the Platform directly from the editor. You can also view and run it on the Platform from the editor, and (for CWL **sbg:draft-2** apps only at this time), edit it on the Platform.

### Settings

The **Settings** tab allows you to set up connections to your Platform accounts.

To open the Settings tab, click ![Settings icon](Images/Settings.png).

#### Adding a Platform account

To add a Platform account:

1. Click __Add an Account__, and specify the Platform URL. For the Seven Bridges Platform the URL is **https://igor.sbgenomics.com**, for the CGC, it's **https://cgc.sbgenomics.com**, and for Cavatica, it's **https://cavatica.sbgenomics.com**. You also need to specify your [Platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token).
1. Click __Apply Changes__. You will see a folder for the Platform in the navigation pane. You can now open existing projects and add and edit apps in those projects.
