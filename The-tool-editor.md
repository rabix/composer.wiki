[[_TOC_]]

### Tool editor layout

![Tool editor screenshot](Images/Tool editor screenshot.png)

This example shows a local tool in the tool editor.

__[1]__ Navigation pane tabs allow you to select from __My Projects__ and __Public Apps__. There is also a search box in this area, and for your local files and projects (selected in this example), the option to open a project, which allows you to add new apps or projects.

__[2]__ Navigation pane showing (in this example) local apps and apps from Platform projects.

__[3]__ Tabs for open workflows and tools.

__[4]__ Tabs for tool editor views (__App Info__, __Visual__, __Test__, __Code__).

__[5]__ Commands available for local apps (__Save__, __Save As__ and __Publish to Platform__).

__[6]__ Tool editor pane. In this example, it shows a local workflow under development.

__[7]__ Object inspector for node for one of the input ports being described in the tool editor. The items shown here vary depending on the object that has been selected, and in some cases, on other selections in the object inspector.

__[8]__ Preview pane showing a preview of the command that is being built up in the tool editor.

__[9]__ Tool status bar, showing the CWL version and error state. For tools, this area also has a toggle to show and hide the preview pane.

### Using the tool editor

If you aren’t familiar with wrapping tools, we suggest you read the [introduction to tool wrapping](Introduction-to-tool-wrapping) before reading about the tool editor.

#### Editor modes

By default, the tool editor opens in __Visual__ view, which contains a section for each component that needs to be defined when the tool is being wrapped. There is also a __Code__ view, which shows the underlying CWL. Changes made in one view are immediately reflected in the other view so you can use whichever view is most convenient.

The __App Info__ view allows you to see and set general information about the tool, for example, the author, and a description of the tool. This information will be available to anyone who uses the tool or places it as a component in a larger workflow.

The __Test__ view allows you to set values for tool input parameters, so you can see the command string that would be generated if the tool was executed with those parameters. You can learn more about the test view [here](#The-tool-editor#using-the-tool-editor_command-preview-and-test).

#### Command preview and test

As you complete the sections in the tool editor, you are building up the parameters and options for the command that will be executed when the tool is run.

The preview pane shows the command that is being built up as you specify values in the various sections of the tool editor. If the preview pane isn’t already shown, click __Preview__ at the bottom right of the tool editor to show it. As you modify the arguments and input ports in the tool editor, the preview command is updated to show the effect this has on the command line command that will be generated from these values.

Initially, the preview pane shows generic placeholder values for input parameters. The __Test__ view allows you to set test values for the input parameters, so you can see the actual command string that would be generated from these values. This is particularly useful if you have used [dynamic expressions](Introduction-to-tool-wrapping#about-dynamic-expressions) for some of your inputs as you can check that the expressions evaluate correctly. Once you have specified the test values for inputs, the preview pane is updated to use those values instead of generic placeholder values.

Any test values you specify are saved with the tool definition.

#### Creating a tool

To create a tool, click ![Plus symbol](Images/Plus.png) at the far right of the editor tabs, select __Create a Command Line Tool__ then follow the instructions.

You can choose whether to create the tool in your local workspace or in a Platform project. You can also choose whether to use the older __sbg:draft-2__ version of CWL, or the latest CWL __v1.0__ version. If you create a local tool, you can choose whether to use YAML format (file extension __.cwl__) or JSON format (file extension __.json__).  Platform tools are always created as JSON.

Read about [CWL formats and versions](Introduction-to-Rabix-and-Rabix-Composer#about-cwl-formats-and-versions) to decide which CWL file format and version to choose.

__Note__: The Platform does not yet allow you to edit CWL v1.0 tools, although you can view tool descriptions and run tools. Support for editing CWL v1.0 tools will be added shortly. There are also minor differences between CWL sbg:draft-2 and CWL 1.0 when wrapping tools.

#### Editing a tool

Click on a tool in the navigation pane to open it in the workflow editor. Each open tool or workflow is shown in a separate tab. You can open and edit local tools and also Platform tools. The tool editor has the following sections:

##### Docker image

This is the location of the Docker image containing the tool.

If the image is in the Seven Bridges image registry, the format is

images.sbgenomics.com/_\<repository\>_/_\<imagename\>_:_\<tag\>_

where:

* _\<repository\>_ is your Platform user name, all in lowercase, and with any non-alphanumeric character in your username replaced with an underscore (“\_”).
* _\<imagename\>_ is the unique name of the image
* _\<tag\>_ by convention, is the version number of the image.

If the image is in Docker hub, the format is

_\<docker-repository\>_:_\<tag\>_

where:

* _\<docker-repository\>_ is the name of the Docker repository containing the image
* _\<imagename\>_ is the unique name of the image
* _\<tag\>_ by convention, is the version number of the image.

##### Base command

The base command is the part of the command before any items you want to specify as inputs to be resolved at runtime. This will include the command itself, and usually the sub-command, if present. It may also include command options and parameters that you want to set to hard-coded values, provided these can be positioned at the start of the command line. Alternatively, hardcoded command options and parameters can be defined as [arguments](#using-the-tool-editor_editing-a-tool_arguments), which can have defined positions in the command line.

You can specify everything in the base command as a single section, or, if you are using CWL sbg:draft-2, you can build this up in multiple sections. If you want to include [dynamic expressions](Introduction-to-tool-wrapping#about-dynamic-expressions) in the base command (CWL sbg:draft-2 only), you will have to use separate sections for each fixed part and each dynamic expression as you can’t mix fixed items and dynamic items in the same section.

__Note__: If you are using CWL v1.0, you cannot include expressions in the base command, so any dynamic expressions need to be specified as an argument, not as part of the base command.

##### Streams

The stream files are optional. They allow you to specify files to use for standard input or standard output.

__Stdin redirect__: If you want to pipe data into standard input when the tool runs, enter the name of the file containing the data here. The filename can include a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

__Stdout redirect__: If you want to save the standard output from the tool, enter the name of the file you want to use here. The filename can include a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

##### Arguments
Arguments are command options and parameters that you want to set to hard-coded values when the tool executes. You can include dynamic expressions in arguments, for example, you could use an argument to specify the name of an output file, and hard-code it to a fixed expression based on the name of an input file.

If the argument could be positioned immediately after the base command in the command line, you could set it as part of the base command instead. But note that CWL v1.0 does not support dynamic expressions in base commands, so if you need a dynamic expression you will have to use an argument.

Set the values in the object inspector as follows:

* __Use command line binding__: whether to use command line binding. Set this option if you need to specify a prefix or a position (or both) for the argument, and clear it if the argument is a simple value or dynamic expression.

* __Prefix__ (shown if **Use command line binding** is selected): any prefix required by the argument. If the prefix is separated from the value by “=”, include “=” in the prefix string. Leave blank if not required.

* __Expression__ (shown if **Use command line binding** is selected): the value to use for the argument. This can be a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

* __Separate value and prefix__(shown if **Use command line binding** is selected): whether there is a space between any prefix and the value.

* __Position__ (shown if **Use command line binding** is selected): the position in the command line to place this argument, if applicable. Position ordering includes both arguments and commands in a single numbering sequence. Position values are relative, not absolute, so, for example, if you had two positional arguments and one positional input, you could specify positions __-1__, __3__ and __99__. Defaults to __0__ if not set.

* __Value__ (shown if **Use command line binding** is cleared): the value to use for this argument. This can be a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

##### Input ports

Input ports correspond to the variable parameters that can be set each time the tool is executed.

The following properties can be set in the object inspector for an input port. For more information, see the [Seven Bridges Platform documentation](http://docs.sevenbridges.com/docs/tool-input-ports#section-basic-information).

* __Required__: whether this input is required.

* __ID__: identifier of the input. This is shown against the input when the tool is placed in a workflow, and is also used to specify the value of the input parameter if the tool is run using Rabix Executor.

* __Type__: the type of the input. Valid values are __array__, __enum__, __record,__ __File__, __string__, __int__, __float__, __boolean__ and __map__ (a JSON/YAML HashMap with string keys and string values, CWL sbg:draft-2 only).

* __Items type__ (only shown if __Type__ is array): The type of the items in the array. Valid values are __enum__, __record__, __File__, __string__, __int__, __float__, __boolean__ and __map__.

* __Allow array as well as single item__ (not shown if __Type__ is array): whether the input is capable of accepting multiple items. If you set __Type__ to a non-array type, and set __Allow array as well as single item,__ the input can either be a single item or an array, whereas if you set __Type__ to __Array__, and set __Items type__ to an element type, execution will fail if a single item is supplied instead of an array.

* __Symbols__ (only shown if __Type__ is __enum__, or __Type__ is __array__ and __Item Type__ is __enum__): a list of the valid values for the input item.

* __Include in command line__ (not shown for __map__): whether to include this input item in the command line. Usually this will be set, as most inputs to the tool will be included in the command line, but occasionally you may want to supply an input to the tool which can be used in dynamic expressions to define other inputs, but doesn’t appear in the command line itself.

* __Value__ (not shown if __Type__ is __record,__ or __Type__ is __array__ and __Item Type__ is __record__): the value to assign to this input. This is optional (the value for an input port will commonly be set when the tool is executed). If supplied, this must be a dynamic expression, which will probably be constructed to transform the value supplied for that input, or to define a default value from other inputs.

* __Position__: the position in the command line to place this input, if applicable. Position ordering includes both arguments and commands in a single numbering sequence. Position values are relative, not absolute, so, for example, if you had two positional arguments and one positional input, you could specify positions __-1__, __3__ and __99__. Defaults to __0__ if not set.

* __Prefix__: any prefix required to identify the input. Leave blank if not required.

* __Separate value and prefix__: whether there is a space between any prefix and the value.

* __Item separator__ (only shown if __Type__ is __array__): the separator to use between the elements in the array. One of __equal__, __comma__, __semicolon__, __space__ or __repeat__ (this sets the separator to __null__, and repeats the prefix in front of every item in the array).

* __Stage input__ (CWL sbg:draft-2 only, and only shown if __Type__ is __record__ or __File__, or __Type__ is array and __Item Type__ is __record__ or __File__): whether to make any file data available in the tool’s working directory. One of __None__ (the file is available as an input to the tool, but isn’t copied into the tool’s working directory) __Copy__ (the file is copied into the tool’s working directory) or __Link__ (a symlink to the file is copied to the tool’s working directory). You can read more about using staged inputs [here](http://docs.sevenbridges.com/docs/tool-input-ports#section-stage-input).

* __Secondary files__ (only shown if __Type__ is __File__, or __Type__ is __array__ and __Item Type__ is __File__, and, for CWL sbg:draft-2, if __Include in command line__ is set): an optional file extension for a secondary file related to this file, if the tool supports it, for example an index file associated with a BAM file. You can read more about using secondary files [here] (http://docs.sevenbridges.com/docs/tool-input-ports#section-secondary-files).

* __Description__: more information about the functionality of the input port. This is provided to help the user of the tool when the tool is placed in a workflow, and does not affect operation of the tool. If provided, the __Label__ value is shown against the input port in the workflow editor. For CWL V1.0 tools only, if the input port __Type__ is __File__, __Files__ specifies the valid file types that can be connected to this port (for example, TXT, BAM).

##### Output ports

Output ports correspond to the items that are produced when the tool is executed.

The following properties can be set in the object inspector for an output port. For more information, see the [Seven Bridges Platform documentation](http://docs.sevenbridges.com/docs/tool-output-ports#section-basic-information).

Set the values in the object inspector as follows:

* __Required__: whether this output is required.

* __ID__: identifier of the output. This is shown against the output when the tool is placed in a workflow.

* __Type__: Type: the type of the output. Valid values are array, enum, record, File, string, int, float, boolean and map.

* __Items type__ (only shown if __Type__ is __array__): The type of the items in the array. Valid values are __enum__, __record__, __File__, __string__, __int__, __float__, __boolean__ and __map__.

* __Allow array as well as single item__ (not shown if __Type__ is __array)__: whether the output is capable of accepting multiple items.

* __Symbols__ (only shown if __Type__ is __Enum__, or __Type__ is __array__ and __Item Type__ is __enum)__: a list of the valid values for the output item.
* __Glob__: A wildcard pattern for the nam
es of the files in the tool’s working directory that will be associated with this output port. For example, setting a value of __\*.bam__ will associate all BAM files with this output port. Note that subfolders are not searched recursively, although you can specify a subfolder as part of the glob syntax if required. You can read more about using globs [here](http://docs.sevenbridges.com/page/glob).

* __Metadata__ (only shown if __Type__ is __File__, or __Type__ is __array__ and __Item Type__ is __File__): the metadata to annotate the file with. The __Inherit__ field allows you to specify which input file to inherit the data from, and you can also add additional metadata as __Key__, __Value__ pairs. You can read more about metadata on the Seven Bridges Platform [here](http://docs.sevenbridges.com/docs/metadata-on-the-seven-bridges-platform), including best practices and predefined metadata fields.

* __Output eval__: a JavaScript expression that will be used to access and manipulate the first 6KiB of the output file or files. Load contents specifies whether the content is actually loaded, and hence can be manipulated, or just read. You can see an example [here](http://docs.sevenbridges.com/docs/tool-output-ports#section-output-eval).

* __Secondary files__ (only shown if __Type__ is __File__, or __Type__ is __array__ and __Item Type__ is __File__): an optional file extension for a secondary file related to this file, if the tool supports it, for example an index file associated with a BAM file. You can read more about using secondary files [here] (http://docs.sevenbridges.com/docs/tool-input-ports#section-secondary-files).

* __Description__: more information about the functionality of the output port. This is provided to help the user of the tool when the tool is placed in a workflow, and does not affect operation of the tool. If provided, the __Label__ value is shown against the output port in the workflow editor. For CWL V1.0 tools only, if the output port __Type__ is __File__, the __Files__ field in this section specifies the valid file types that can be connected to this port (for example, __TXT__, __BAM__).

##### Computational Resources

Computational resources specify the minimum resource requirements for the tool. The execution will fail if the resources specified here cannot be allocated.

* __Memory (min)__: the minimum amount of memory required to execute the tool. This can include a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

* __CPU (min)__: the minimum number of CPUs required to execute the tool. This can include a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).


##### Hints
Hints specify execution requirements and suggestions, for example, the AWS instance type to use.
Class: the class of hint you are setting. The available classes are listed [here](http://docs.sevenbridges.com/docs/list-of-execution-hints).

* __Value__: the value of the hint. This can be a [dynamic expression](Introduction-to-tool-wrapping#about-dynamic-expressions).

##### Files

These are any additional files the tool needs to run that aren’t already included in the Docker container. For example, you could specify a configuration file here instead of installing it in the Docker container. Any files specified here will be created in the working directory when the tool executes.

* __File name__: the name of the file to be created when the tool executes. This can be a [dynamic expression](Introduction-to-tool-wrapping#about-dynamicexpressions).

* __File content__: the contents of the file.This can include [dynamic expressions](Introduction-to-tool-wrapping#about-dynamic-expressions).

##### App Info tab

The App Info tab contains information about the tool. This information is shown when the tool is placed in a workflow.

Hover over a field to see the __Edit__ option.
