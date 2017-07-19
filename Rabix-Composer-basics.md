### UI Tour

When you open Rabix Composer for the first time you will see the welcome tab, with some tips to help you set up your workspace and get started. The welcome tab is the introductory tab for the tool and workflow editor. You will also see a navigation pane on the left.

Once you have [added a local workspace](Configuration#adding-a-local-workspace) the **My Projects** tab of the navigation pane shows the tools, workflows and other files in your local workspace. If you have [connected a Platform account](Configuration#connecting-a-platform-account), the **My Projects** tab also shows the tools and workflows in your Platform projects, and the **Public Apps** tab shows the public tools and workflows on the Platform. If you have connected more than one platform account, only one can be active at a time, and you will see the tools and workflows from the active  account.

When you double-click an app (a workflow or tool) in the navigation pane, the app opens in the Rabix Composer editor. Each app opens in a separate tab. Workflows open in the [workflow editor](Rabix-Composer-basics#the-workflow-editor) and tools open in the [tool editor](Rabix-Composer-basics#the-tool-editor). If you select an object in the editor, you may also see the _object inspector_ on the right hand side. The object inspector shows you more information about the selected object and allows you to view and set its properties.

### The workflow editor

The Rabix Composer workflow editor allows you to create and edit workflows, either locally or directly on the Platform. When you are ready, you can publish your workflow to the Platform from the workflow editor. You can also open Platform workflows directly from the workflow editor.

You can read more about the workflow editor [here](The-workflow-editor).

There are also some tutorials which walk you through the process of creating and running some simple workflows in the workflow editor. You can learn how to:

* [create and execute a workflow on the Platform](Workflow-editor-tutorial-1)
* [create and execute a local workflow](Workflow-editor-tutorial-2)

### The tool editor

The Rabix Composer tool editor allows you to describe command line tools in CWL so they can be run as apps or used in workflows with other tools and apps. The process of creating a Platform tool from a command line tool is often called _wrapping the tool_.

Like the workflow editor, the tool editor allows you to create tools locally or directly on the Platform. When you are ready, you can publish your tool to the Platform from the tool editor. You can also execute Platform tools from the tool editor.

You can read more about the tool editor [here](The-tool-editor).

If you are not familiar with the tool wrapping process, or if you would like a refresher, we recommend you read the [introduction to tool wrapping](Introduction-to-tool-wrapping) then follow this simple [tool editor tutorial](Tool-editor-tutorial-1) before using the tool editor to wrap your first tool.

### Saving and publishing apps

When you are satisfied with your app (tool or workflow) you can click the **Save** icon ![Save icon](Images/Save.png) at the top right of the editor to save it.

You can also:

* Click the **Publish to Platform** icon ![Publish to Platform icon](Images/Publish-to-platform.png) to publish the app to a Platform project (local apps only)
* Click the **Open on Platform** icon ![Open on Platform icon](Images/Open-on-platform.png) to view the app on the Platform (Platform apps only). From there, you can run the app, and, for CWL sbg:draft-2 apps only, also edit them.
* Click **Revision** to view the revision history of the app (Platform apps only).

### Testing apps

If you created your app locally you can test it locally using [Rabix Executor](https://github.com/rabix/bunny)) or another CWL executor (see [the tutorial on creating and executing a local workflow](Workflow-editor-tutorial-2) for an example of using Rabix Executor to test a workflow).

If you are a Platform user, this is a useful approach while you are developing an app, as execution is usually faster, and you will not incur Platform computation charges. Then, when your app is working as expected you can [publish it](#saving-and-publishing-apps) to the Platform directly from the editor. You can also view and run it on the Platform from the editor, and (for CWL **sbg:draft-2** apps only at this time), edit it on the Platform.

### Settings

The **Settings** tab allows you to set up connections to your Platform accounts.

To open the Settings tab, click the drop-down arrow at the top right of the application, then select **Settings**.

#### Adding a Platform connection

To add a Platform connection:

1. In the **Settings** tab, click **Add a Connection**, then in the **Platform** drop-down list, select the platform you want to connect to.
1. Enter your [Platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token) and click **Apply**. The new connection is shown in the platform list and becomes the active connection. The new connection is also shown in the drop-down list at the top right of the application. You will also see a folder for the platform in the left-hand navigation pane. You can now close the **Settings** tab.

You can now open existing projects and add and edit apps in those projects.

### Changing the active platform connection

To change the active platform connection, click the drop-down arrow at the top right of the application, and select the  platform connection that you would like to become the active connection.

You can also activate and deactivate platform connections from the **Settings** tab.
