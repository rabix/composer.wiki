[[_TOC_]]

### Wrapping samtools sort

#### Time to complete

20 minutes plus platform execution time (approximately 5 minutes with smaller files and 75 minutes with larger files).

#### Objective

In this tutorial, we will:

- identify the options for the command line tool and determine which ones we want to expose to the users in the wrapped tool
- create the docker image containing the tool and the environment it needs to run
- use the tool editor to describe the tool and the options we are exposing
- use Rabix Executor to run and test our tool locally  
- upload our tool to the platform and run it as a task on the platform.

This tutorial uses the concepts explained in the [introduction to tool wrapping](Introduction-to-tool-wrapping). If you are not familiar with tool wrapping, then we recommend you read that section first.

#### Prerequisites

Before starting this tutorial, you need to:

- [Install Rabix Composer](getting-started#installing-rabix-composer)
- Set up Rabix Composer
    - [add a local workspace](getting-started#adding-a-local-workspace)
    - [connect a platform account and add at least one platform project to your workspace](getting-started#connecting-a-platform-account)
- [Install Rabix Executor and pre-requisites](https://github.com/rabix/bunny)
- [Install Docker](http://docs.sevenbridges.com/docs/install-docker).

#### Step 1: Identify the required options for the command line

In this tutorial, we’ll wrap **samtools sort**, one of the tools in the [samtools suite] (http://www.htslib.org/doc/samtools.html). **samtools sort** takes an input BAM-format file containing short DNA sequence reads and sorts it.

To keep the example simple, we will use the default values for most parameters and options, and aim to build a command line that looks like:

    samtools sort -O bam -T tmp_ -o <sorted-bam-file.bam>  <input-bam-file.bam>

The command breaks down as follows:

- **samtools sort**: the command and subcommand. This corresponds to the _base command_.
- **-O bam** the format of the output file. As we are hard-coding this rather than allowing the user to specify it when the tool is run, so this is an _argument_.
- **-T tmp_**: the prefix to use for the temporary files. Again,as we are hard-coding this rather than allowing the user to specify it when the tool is run, so this is an _argument_.
- **-o \<sorted-bam-file.bam\>**: the name of the output file to generate. We want to allow the user to specify the name of the output file as an input to the command, so this is an _input port_. Note that the file that is generated will be an _output port_.
- **\<input-bam-file.bam\>**: the BAM file to be sorted. We want to allow the user to specify this file as an input to the command, so this is an _input port_.

Alternatively, we could use a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions) to derive the output file name from the input file name. For example, we could set the output file name to **\<input-bam-file>\_sorted.bam** where _\<input-bam-file\>_ is the first part of the input file name. In this case, when the tool is run, the user will no longer need to specify a value for the output filename. So the output filename parameter is no longer an input port (specified when the tool is run) but an argument containing a dynamic expression (either fixed, or derived automatically from other information). We won’t use dynamic expressions in this tutorial, but in the next tutorial, we’ll see how to [modify this example to use a dynamic expression](#Tool-editor-tutorial-2).

#### Step 2: Create the docker image

**Note:** A Docker image in the image repository can be accessed by anyone who knows the path and name. So you should avoid including any sensitive data in the image.

Open a terminal window and enter

    docker run -ti ubuntu

to create a Docker container from the **ubuntu** base image. In this case we are using a minimal ubuntu base image as that is suitable for **samtools**, but you can start with any image that is suitable for the tools you want to use.

The terminal prompt changes to **root@\<containerid\>** where _\<containerid>_ is a unique id for the Docker container you are creating. Make a note of **\<containerid>** as you will need it shortly.

Load the image with the tools you need. In this case, you need to enter the following commands to download and build **samtools**.

    # Update the package index inside the container
    apt-get update
    # Install the tools we need to download and compile SamTools
    apt-get install wget build-essential zlib1g-dev libncurses5-dev
    # Download the SAMtools source code (version 1.2 or a later version of you prefer)
    wget https://github.com/samtools/samtools/releases/download/1.2/samtools-1.2.tar.bz2
    # Unpack the archive
    tar jxf samtools-1.2.tar.bz2
    # Go into the directory containing the unpacked Samtools source code
    cd samtools-1.2
    # Compile the code
    make
    # Install the resulting binaries
    make install

Test that the **samtools** executable has been installed and built successfully. Enter

    samtools --version

and verify that the version information for **samtools** is displayed.

Exit the container (remember to make a note of the container id).

    exit

#### Step 3: Save the docker image

To save the container as an image in the Seven Bridges image repository, in the terminal window, enter

    docker login images.sbgenomics.com

When prompted for a username, enter your platform username. When prompted for a password, enter your [platform authentication token](http://docs.sevenbridges.com/docs/get-your-authentication-token) _not_ your platform login password.

You will see a message saying the login has succeeded, then you will be returned to the terminal prompt. Note that this login times out after a while, so if you don’t access the Seven Bridges image repository promptly, you may need to log in again in order to do so.

Commit the image to the repository as follows:

    docker commit <containerid> images.sbgenomics.com/<username>/samtools:v1

where _\<containerid>_ is the containerid you made a note of above, _\<username>_ is your platform username, modified if necessary to be all in lowercase, and with any hyphens or full stops replaced by underscores. In this example, we  have called the image **samtools**, and have tagged it as **v1**. If the commit is successful, you will see a message similar to this:

    sha256:4dcd3c6911776ba0417e322dd40d0d4881e1806f9b3027516888798b21b8203f

Push the image to the image registry

    docker push images.sbgenomics.com/<username>/samtools:v1

where _\<username>_ is your platform username, modified if necessary, as above.

If the push is successful, you will see several messages, ending with a message similar to this:

    v1: digest: sha256:64a47b5dcdb95a4b6184e880365694b40e1cd85e4151074a11ba1f37c8b56f1f size: 1570

If you want to know more about Docker commands, you will find a list of common Docker commands [here](http://docs.sevenbridges.com/docs/core-docker-commands).

#### Step 4: Describe samtools sort in the tool editor

To describe samtools sort in the tool editor, you need to to:

xxx - still deciding how to lay this bit out. The links don't work either.

- [create a new tool]()
- [specify the docker image]()
- [specify the base command]()
- [specify the arguments]()
- [specify the input ports]()
- [specify the output ports]()
- [save the tool]().

### Create a new tool

In Rabix Composer, click __+__, then select __Create a command line tool__. Enter the following:

- **App Name**: enter **samtools-sort**
- **CWL version**: enter **sbg:draft-2**
- **App Type**: select **Command line tool**
- **Destination Folder**: select **Choose a local folder**, and select a folder in your local workspace. Leave the default **Save As** name as **samtools-sort.cwl**. Click **Done**

Click **Create** to create the tool. The tool editor opens.

### Specify the Docker image

In the Docker Image section of the tool editor, set **Docker repository** to **images.sbgenomics.com/\<username>/samtools:v1** where _\<username>_ is your platform username, all in lowercase, and with any hyphens or full stops replaced by underscores.

### Specify the base command

In the **Base Command** section of the tool editor, enter **samtools sort**.
Click **Preview** at the bottom right to open a preview pane showing a preview of the command we are building up. You should see **samtools sort** in the preview pane.

### Specify the arguments

We need to specify the output file format as a fixed argument (the string is **-O bam**).

In the **Arguments** section of the tool editor, click **Add an Argument**. An argument is added and the object inspector opens on the right hand side showing the properties of the argument.

In the object inspector:

xxxx slightly different format to section above. Make consistent with Workflow editor as far as possible

- Leave **CommandLineBinding** selected
- Set **Prefix** to **-O**
- Set **Expression** to **bam**
- Leave **Separate Value and Prefix** selected (the syntax requires a space between the prefix and the expression)
- Leave **Position** set to **0** (as long as this argument is after the base command at the beginning of the command line and before the input file at the end of the command line, the actual position relative to the other items on the command line doesn’t matter).
-
In the preview pane you should see **samtools sort -O bam**.

We also need to specify the temporary file prefix as a fixed argument (the string is **-T tmp\_**).

In the **Arguments** section of the tool editor, click **Add an Argument**. Then, in the object inspector:

- Leave **CommandLineBinding** selected.
- Set **Prefix** to **-T**
- Set **Expression** to **tmp_**
- Leave **Separate Value and Prefix** selected (the syntax requires a space between the prefix and the expression)
- Leave **Position** set to **0** (as long as this argument is after the base command at the beginning of the command line and before the input file at the end of the command line, the actual position relative to the other items on the command line doesn’t matter).

In the preview pane you should see **samtools sort -O bam -T tmp**.

### Specify the input ports

We need to specify the name of the output file as an input port (the string is **-o <sorted-bam-file>.bam**).

In the **Input ports** section of the tool editor, click **Add an Input**. An input port is added, with a default name of **input**, and the object inspector opens on the right hand side showing the properties of the input.

In the object inspector:
- Select **Required**. This will be a mandatory input.
- Set **Id** to **sorted_file_name**.
- Set **Type** to **String**.
- Leave **Allow array as well as single item** unselected.
- Select **Include in Command Line**.
- Leave **Value** blank. This is where we could insert a dynamic expression to derive the name as a function of the input file name if we wanted to. Because we have left this blank, the user of the tool will be asked to specify a value when the tool executes.
- Set **Position** to **0** (as long as this part of the command is after the base command at the beginning of the command line and before the input file at the end of the command line, the actual position relative to the other items on the command line doesn’t matter).
- Set **Prefix** to **-o**.
- Leave **Separate Value and Prefix** selected.
- Expand the **Description** drop-down, and set **Label** to **Sorted file name**. Add a Description if you like. When the tool is placed in a workflow, the Label is displayed against the output port (if not supplied, the Id is used instead).

In the preview pane, you should see **samtools sort -O bam -T tmp -o sorted_file_name**.

- To specify a dummy value, instead of the placeholder value, sorted_file_name, click the **Test** tab, and in the **Uncategorised** section, for **sorted-file-name** enter **sorted.bam**.

- In the preview pane, you should now see **samtools sort -O bam -o sorted.bam**. Click **Visual** to go back to the tool editor.

We also need to specify the input file as an input port. In the **Input ports** section of the tool editor, click **Add an Input**.

In the object inspector:
- Select **Required**.
- Set **Id** to **input_bam_file**.
- Set **Type** to **File**.
- Leave **Value** blank.
- Set **Position** to **1** (this must appear in the command line after the other arguments and inputs).
- Leave **Prefix** blank.
- Leave **Separate Value and Prefix** selected.
- Expand the **Description** drop-down, and set **Label** to **Input BAM file**. Add a Description if you like. Set **File types** to **BAM** (only valid for CWL v1.0 workflows). When the tool is placed in a workflow, the **Label** is displayed against the inout port (if not supplied, the Id is used instead). For CWL V1.0 tools only, File types allows the workflow editor to check that output nodes are connected to input nodes of the correct type.

In the preview pane, you should see **samtools sort -O bam -T tmp -o sorted.bam /path/to/input.ext**. Click **Visual** to go back to the tool editor.

- To specify a dummy value instead of the placeholder value, **/path/to/input.ext**, click the **Test** tab, and in the **Uncategorised** section, for i**nput_bam_file** enter unsorted.bam.

In the preview pane, you should now see **samtools sort -O bam -o sorted.bam unsorted.bam**, which is the command we wanted to generate. Click **Visual** to go back to the tool editor.

### Specify the output port

Now we need to specify the output file as an output port. Note that we have already set the _name_ of the output file as an _input_. But we also need to specify an output port for the file in order to retrieve the output. In the **Output ports** section of the tool editor, click **Add an Output**. An output port is added and the object inspector opens on the right hand side showing the properties of the output.

In the object inspector:

- Select **Required**.
- Set **Id** to **sorted_bam_file**.
- Set **Type** to **File**.
- Set **Glob** to **\*.bam**. This means that any file that matches this filter will be reported as an output of the tool. We could use a dynamic expression instead to specify only files that match the specified output file name, but this simpler option will be enough for now.
- Expand the **Description** drop-down, and set **Label** to **Input BAM file**. Add a Description if you like. Set **File types** to **BAM** (only valid for CWL v1.0 workflows). When the tool is placed in a workflow, the Label is displayed against the output port (if not supplied, the Id is used instead) and, for CWL V1.0 tools only, File types allows the workflow editor to check that output nodes are connected to input nodes of the correct type.

### Save the tool description

Click the **Save** icon iii at the top right to save the tool description.

## Test the tool locally

Testing the tool locally allows you to rapidly check that you have wrapped it correctly and that it generates the results you expect before uploading it to the platform.

Firstly, we need to obtain a BAM file. We’ll download a paired end read file from the platform public files. It’s small, and won’t take too long to download or process. On the platform, select __Data > Public Reference files__ and enter __G26234.HCC1187\_1M.aligned.bam__ in the search box.

Click on the file of this name (not the one ending with .__bai__) then click __Download__.

Open a terminal window in the folder where you downloaded Rabix Executor. To run it, we will use the following format of the command

    ./rabix <app-name> -- \{--<input-id> <input-value>} . . .

where _\<app-name>\_ is the name of the tool we are testing, _\<input-id\>_ is the id of one of the tool input ports, and _\<input-value\>_ is the value we want to assign to that port. In our case, we have two input ports. We will set input port id __input_bam_file__ to the file we have just downloaded, and input port id __sorted_file_name__ to __sorted.bam__.

So, in the terminal window enter (on a single line)

    ./rabix <path-to-tool>/samtools_sort.cwl -- --input_bam_file <path-to-bam-file>/G26234.HCC1187_1M.aligned.bam
    --sorted_file_name sorted.bam

where _\<path-to-tool\>_ is the location where you saved __samtools_sort.cwl__ and _\<path-to-bam-file\>_ is the location where you saved the downloaded BAM file.

When the command completes, you will see

    [INFO] Job root has completed

followed by some information about the task, and the location of the output file.

#### Test the tool on the platform

When you are happy that the tool is working, you can publish it to the platform and run it with real data. Before doing this, ensure you have added at least one platform project to your workspace.

We are going to use a typical BAM file from the 1000 Genomes project to test the tool on the platform, so first you need to copy it to your project. On the platform, select __Data > Public Reference files__ and enter __NA12878.ga2.exome.maq.raw.bam__ in the search box. Note that this is a far bigger file than we used above, and the task will take longer to run (around 150 minutes).

__Note__: If you prefer, you could use the paired end read file we used to test the tool locally instead, as this will return a result in a few minutes. If so, search for __G26234.HCC1187_1M.aligned.bam__ instead.

Select the file then click __Copy to__, and specify a destination project of your choice.

In Rabix Composer, open the local __samtools-sort__ app. Click the Publish to Platform icon iii to publish it to a platform project. Specify an __App Name__ of your choice and the __Destination Project__ you copied the test data file to, then click __Publish__. The tool is copied to the platform and shown below the appropriate project folder in the Rabix Composer navigation pane.

In Rabix Composer, open the platform copy of the tool (XXXX more detail here), then click  to view the app on platform. From here, click __Run__ to create a task to run the tool. Note that this doesn’t actually run the tool: it just creates a task from which the tool can be run.

You will see warning messages on the __Set Input Data__ tab because no inputs have been specified yet. Click __Select Files__, and select __NA12878.ga2.exome.maq.raw.bam__. Click __Save__.

Go to the __Define App Settings__ tab and for __sorted_file_name__, enter __sorted_bam_file.bam__. Click __Run__.

This analysis will take around 75 minutes to run, and you will receive an email when it completes.

#### Step 10: View the results

When you receive the notification email, click the link in the email to view the results. You should see that the task was successful and that a single 17.8GB output file, __1\_sorted\_bam\_file.bam__ was created containing the sorted BAM data .
