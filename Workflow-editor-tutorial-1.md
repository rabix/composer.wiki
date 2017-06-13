[[_TOC_]]

### Creating and executing a workflow on the platform

#### Time to complete

10 minutes plus platform execution time (approximately 3 minutes).

#### Objective

In this tutorial, we will:

- view the apps available on the platform
- learn about the main features of the Rabix workflow editor
- use the Rabix workflow editor create a simple workflow on the platform containing a single tool and its inputs and outputs
- run the workflow as a task on the platform

The tool we will use in the workflow is __FASTQC__, which reads a set of sequence files and produces a quality report for each one as a zip file.

__Note__: In this tutorial, we use Rabix Composer to create a simple workflow directly on the platform. This is a straightforward example to get you familiar with Rabix Composer. For a more complex workflow, you would often choose to develop and test the workflow locally, before publishing it to the platform and testing it there. [Workflow editor tutorial 2](Workflow-editor-tutorial-2) shows you how to do that.

#### Prerequisites

Before starting this tutorial, you need to:

* [Install Rabix Composer](getting-started#installing-rabix-composer)
* Set up Rabix Composer
    * [add a local workspace](getting-started#adding-a-local-workspace)
    * [connect a platform account and add at least one platform project to your workspace](getting-started#connecting-a-platform-account).

#### Step 1: View the apps available on the platform

Open Rabix Composer. In the navigation pane, click __Public Apps__ to see a list of all the public apps available on the platform. You can organize the apps by toolkit or by category, or you can search for an app  by name or partial name. Apps may be tools (shown as ![Tool icon](Images/Tool.png) iii) or workflows (shown as ![Workflow icon](Images/Workflow.png) iii).

In the left-hand navigation pane, click __My Apps__ to see your local files and your projects on the platform. In the __Local Files__ section you will see all the files you have in your local workspace, not just the tools and workflows. In the __Platform__ section you will see all the projects you can access on the platform. Click on a project to see the apps available in that project.

When you use the workflow editor to create workflows, you will be able to drag apps from any of these locations directly onto your workflow canvas.

#### Step 2: Use Rabix Composer to create a workflow on the platform

Click __+__ at the top right to create a new tab in the editor.

In the tab that is created, click __Workflow__, then __Seven Bridges__.

Specify __Tutorial1__ for the app name, and take care to set CWL Version to __sbg:draft-2__ (unlike Rabix Composer, the platform does not yet fully support CWL 1.0). Leave the app type as __Workflow__, and choose a destination project from the drop-down.

Click __Create__ to create the workflow on the platform. The new workflow opens in the __Graph__ view.

#### Step 3: Use the visual editor to add the FastQC tool to the workflow

In the navigation pane, click __Public Apps__ and enter __FastQC__ in the search box. Select the tool called __FastQC__ and drag it from the left-hand side to the workflow canvas (tools have this icon ![Tool icon](Images/Tool.png) iiii). The __FastQC__ tool is placed on the workflow canvas with one input port and one output port.

Hover over the tool to see the name of each port.

#### Step 4: Add an input and an output to the workflow

Inputs and outputs allow us to specify the workflow input and output when the workflow is run as a task, or used as a component in a larger workflow.

Hover over the tool input port (labelled __Input file__) and drag it to the left until you see a dotted circle. Release it to add a workflow input labelled __input_fastq__. Repeat the action for the tool output port (labelled __Report Zip__) to add a workflow output __report_zip__.

__Tip__: If you want to delete a tool, connection, input or output from the workflow canvas, click it, then press the __Backspace__ key on your keyboard, or click the scissors icon ![Cut icon](Images/Cut.png) iii at the bottom right of the workflow editor. You can undo the deletion (or any other action) by selecting __Edit > Undo__ from the main menu.

#### Step 5: Inspect the CWL code for the workflow

In the workflow editor, click __Code__ to see the CWL for this workflow. It is possible to edit the CWL directly, then switch seamlessly back to one of the other views and view the changes. We won’t do that in this tutorial, so click __Graph View__ to return to the workflow canvas.

#### Step 6: Save the workflow

Click the __Save__ icon ![Save icon](Images/Save.png) iiii at the top right of the workflow canvas, add a revision note, then click __Publish__ to publish the app to the Platform.

#### Step 7: View the workflow on the platform

In the workflow editor, click the __Open on Platform__ icon ![Open on platform icon](Images/Open on platform.png) iii to open the app in the platform workflow editor. You can also open your app directly on the platform (you will find your app on the __Apps__ tab of the project you created it in). Note that the platform workflow editor shows additional input ports for FastQC, because these are optional ports, and by default, Rabix Composer only shows mandatory ports to avoid clutter.

#### Step 8: Get sample data files needed to test the workflow

To test the workflow on the platform, we are going to use paired-end read files, as these are small so the workflow will run quickly. On the platform, select __Data > Public Reference files__ and in the search box, enter __merged-tumor.converted__. You should see two files, __merged-tumor.converted.pe\_1.fastq__ and __merged-tumor.converted.pe\_2.fastq__. Paired-end read files are normally processed as a pair, so select both files then click __Copy to__, and specify the destination project containing the workflow you have just created.

#### Step 9: Run the workflow on the platform

In the workflow editor, click the __Open on Platform__ icon ![Open on platform icon](Images/Open on platform.png)iii to open the app in the platform workflow editor.

In the platform workflow editor, click __Run__ (top left of the workflow editor). This prepares a task to run the workflow, but, despite the name, doesn’t actually run it. A draft task is created, and shows an error for the __#input_fastq__ parameter. This simply means you must supply a value for this parameter before you can run the task.

On the platform, click __Select Files__, then select the two files you copied to the project just now, __merged-tumor.converted.pe\_1.fastq__ and __merged-tumor.converted.pe\_2.fastq__. Click __Save__. You have now supplied two files to feed into the workflow’s input.

Click __Run__. The task should take around 3-5 minutes to run. You will receive an email when it completes.

#### Step 10: View the workflow results

When you receive the notification email, click the link in the email to view the results. You should see that the task was successful and that two output files __\_4\_merged-tumor.converted.pe\_1\_fastqc.zip__ and __\_4\_merged-tumor.converted.pe\_2\_fastqc.zip__ were created.

These files contain information about the quality of the paired end read input files. In [workflow editor tutorial 2](Workflow-editor-tutorial-2), we will create a workflow that also includes a step to convert these zip files into a format that can be viewed on the platform.
