[[_TOC_]]

### Creating and executing a workflow locally and on the platform

Don't forget to fix the images!!!

#### Time to complete

10 minutes plus platform execution time (approximately 5 minutes).

#### Objective

In this tutorial, we will:

* create a local workflow containing two public tools, their inputs, outputs and connections
* learn about some additional features of the workflow editor
* use Rabix Executor to run and test our workflow locally  
* upload our workflow to the platform, execute it there, then view the output data graphically.

As before, we will use __FASTQC__, which reads a set of sequence files and produces a quality report for each one as a zip file. We will connect the output zip files from __FASTQC__ to __SBG Html2b64__, which converts the quality data into __b64html__ format, which can be displayed graphically.

#### Prerequisites

Before starting this tutorial, you need to:

* [Install Rabix Composer](getting-started#installing-rabix-composer)
* Set up Rabix Composer
    * [add a local workspace](getting-started#adding-a-local-workspace)
    * [connect a platform account and add at least one platform project to your workspace](getting-started#connecting-a-platform-account)
* [Install Rabix Executor and pre-requisites](https://github.com/rabix/bunny).

#### Step 1: Use Rabix Composer to create a local workflow

Open Rabix Composer.  Click __+__ at the top right to create a new tab in the editor.

In the tab that is created, click __Create a Workflow__, then __Local Files__.

Specify __Tutorial2__ for the app name, and take care to set CWL Version to __sbg:draft-2__ as we will eventually run this app on the platform. Leave the app type as __Workflow__, and choose a destination folder for the workflow.

Click __Create__ to create the local workflow. The new workflow opens in the __Graph__ view.

#### Step 2: Use the visual editor to add the FastQC and SBG Html2b64 tools to the workflow

In the navigation pane, click __Public Apps__ and enter __FastQC__ in the search box. Select the tool called __FastQC__ and drag it from the left-hand side to the workflow canvas (tools have this icon ![Tool icon](Images/Tool.png) iiii). The __FastQC__ tool is placed on the workflow canvas with one input port and one output port.

Repeat the process to add __SBG Html2b64__ (also listed in the __Public Apps__ tab).

__FastQC__ reads a set of sequence files and produces a quality report for each one as a zip file. __SBG Html2b64__ takes a quality report zip file and converts it into a format that can be displayed graphically on the platform.

#### Step 3: Inspect the tool details for SBG Html2b64

Double click on __SBG Html2b64__. The object inspector opens on the right, showing the properties of the tool. Click __App Info__ to see the information that was provided by the creator of the tool.

Click __Inputs__. This shows the tool input ports. In this case, note that there is an input port called __Input file__, but that there is no input port shown for that tool in the workflow editor. That’s because the tool creator made this input port optional. The Rabix Composer workflow editor doesn’t show optional ports unless they are enabled, to avoid clutter, whereas the workflow editor on the platform shows all ports. We think making this port optional is probably an oversight by the tool creator, but you can enable the port now, by clicking the __Show__ toggle. You can now see the input port in the tool editor.

Click __Step__. You will see some information about this step in the workflow (tool __Html2b64__). We will use see how to use some of these fields shortly.

#### Step 4: Connect the tools and add workflow inputs and outputs

Remember you can delete tools, connections, inputs and outputs using the __Backspace__ key or the scissors icon ![Cut icon](Images/Cut.png) iii at the bottom right of the workflow editor, and undo the deletion using __Edit > Undo__.

Hover over the tool input port of __FASTQC__ (labelled __Input file__) and drag it to the left to add a workflow input labelled __input_fastq__.

Hover over the __FASTQC__ output port, and start dragging as before. But this time, connect to the input port of __SBG Html2b64__. As you drag you will see the port you are aiming for turn green, indicating that it requires the same data type as the output you are connecting, so the connection will be valid.

Hover over the __SBG Html2b64__ output port and drag it to create a workflow output. This will be the final output of the workflow, formatted in a way that can be displayed graphically on the platform.

Finally, go back to __FASTQC__, hover over the output port again, and drag to create another workflow output. This means that your intermediate zip file will also be saved as a workflow output. In a more complex workflow, saving intermediate files can make debugging easier.

Your workflow should now look like this.

![Example workflow](Images/Workflow tutorial 1.png) iiii

#### Step 5: Scatter the output from FastQC into multiple instances of SBG Html2b64

Scattering is a process that allows you to take an output array from one tool or workflow, split it into single items, then pass each item to a separate instance of the receiving tool. Usually this is done to reduce processing time, as the multiple instances may be able to run concurrently. But here it’s necessary because __FastQC__ outputs an array of files but __SBG Html2b64__ can only process a single input file. __SBG Html2b64__ will report an execution error if the input isn’t scattered into multiple single instances of the tool.

To scatter the input into __SBG Html2b64__, double-click on __SBG Html2b64__ in the workflow editor to show the properties panel. Click __Step__, and select the __Scatter__ drop-down to see a list of the inputs that can be scattered. Select __Input file (#input_file)__.

#### Step 6: Save the workflow

Click the __Save__ icon ![Save icon](Images/Save.png) iii at the top right of the workflow canvas, then click __My Apps__ in the navigation pane. You will see the workflow you have just created in your local workspace.

#### Step 7: Get local copies of the platform files needed for the workflow

We’ll download a local copy of the paired end read files we used in the [workflow editor tutorial 1](http://127.0.0.1:4567/Workflow-editor-tutorial-1). On the platform, select __Data > Public Reference files__ and enter ~__merged-tumor.converted__ in the search box. You should see two files, __merged-tumor.converted.pe\_1.fastq__ and __merged-tumor.converted.pe\_2.fastq__. Select both files then click __Download__ and save them to your local workspace.

#### Step 8: Run the workflow locally using Rabix Executor

Open a terminal window in the folder where you downloaded Rabix Executor. To run it, we will use the following format of the command

    ./rabix <app-name> -- \{--<input-id> <input-value>} . . .

where _<app-name>_ is the name of the tool we are testing, _<input-id>_ is the id of a tool input ports, and _<input-value>_ is the value we want to assign to that port.

In our case, we have one input port, __input_fastq__, but we have two __FASTQ__ files to supply to it. So we need to specify the __--input_fastq__ option twice on the command line, once for each file.

So, in the terminal window enter (on a single line)

    ./rabix <path-to-tool>/tutorial2.cwl --
    --input_fastq <path-to-fastq-files>/merged-tumor.converted.pe_1.fastq
    --input_fastq <path-to-fastq-files>/merged-tumor.converted.pe_2.fastq

where _\<path-to-tool\>_ is the location where you saved __tutorial2.cwl__ and _<\path-to-fastq-files\>_ is the location where you saved the paired-end read files.

This should take a two or three minutes to run, When it completes, you will see

    [INFO] Job root has completed

twice, once for each of the two output files that were created, followed by some information about the task, and the location of the output files.

#### Step 9: Publish the workflow to the platform and run it

When you are happy that the workflow runs as you expect locally, you can publish it to the platform and run it with real data. We will use the same paired-end reads to test the tool on the platform. If you followed [workflow editor tutorial 1](Workflow-editor-tutorial-1), you have already copied them from the public reference files to the project. If not, copy these files to your platform project now (see [workflow editor tutorial 1, step 8](Workflow-editor-tutorial-1#creating-and-executing-a-workflow-on-the-platform_step-8-get-sample-data-files-needed-to-test-the-workflow)).

To publish the workflow to the platform, in Rabix Composer, in your local files, open the __Tutorial2__ app. Click the __Publish to Platform__ icon ![Publish to platform icon](Images/Publish to platform.png) iii to publish it to the platform. Specify an __App Name__ of your choice and the __Destination Project__ project that you used in Tutorial 1, then click __Publish__. The tool is copied to the platform and shown below the appropriate project folder in the Rabix Composer navigation pane.

In Rabix Composer, open the platform copy of the tool, then click ![Open on platform icon](Images/Open on platform.png) iiii to open the app on platform. From here, click __Run__ to create a task to run the tool. Note that this doesn’t actually run the tool: it just creates a task from which the tool can be run.

You will see warning messages on the __Set Input Data__ tab because no inputs have been specified yet. Click __Select Files__, and select __merged-tumor.converted.pe\_1.fastq__ and __merged-tumor.converted.pe\_2.fastq__. Click __Save__.

There are no app settings required, so just click __Run__ to run the task. This analysis will take around five minutes to run, and you will receive an email when it completes.

#### Step 10: View the results

On the task page for this execution on the platform, you can see the output files. There are two __b64html__ files and also the two intermediate zip files which we saved as an output from the workflow as well.

In the __Outputs__ column on the right hand side of the page, click __merged-tumor.converted.pe\_1\_fastqc.b64html__ to see a graphical representation of the quality data in __merged-tumor.converted.pe\_1\_fastqc.zip__.
