[[_TOC_]]

### Workflow editor layout

# INSERT GRAPHIC HERE

This example shows a public workflow, RSEM 1.2.31 Workflow With Star Aligner, in the workflow editor.

__[1]__ Navigation pane tabs allow you to select from My Projects and Public Apps. There is also a search box in this area, and for public apps (selected in this example), the option to group the apps by toolkit or by category.

__[2]__ Navigation pane showing (in this example) the public apps on the platform, grouped by toolkit.

__[3]__ Tabs for open workflows and tools.

__[4]__ Tabs for workflow editor views (App Info, Graph and Code)

__[5]__ Commands available for platform apps (Open on Platform, Save and View Revisions)

__[6]__ Workflow editor pane showing a public workflow from the platform, RSEM 1.2.31 Workflow With Star Aligner.

__[7]__ Object inspector for tool node RSEM Prepare Reference in the workflow

__[8]__ Editor functions (xxx to zoom in, xxx to zoom out, xxx to fit the image to the screen, xxx to redraw the layout and  to delete the selected item from the workflow).

__[9]__ Workflow status bar, showing the CWL version and the error state.

### Using the workflow editor

#### Editor modes

By default, the workflow editor opens in Graph View, which shows a visual representation of the workflow and allows you to edit the workflow by dragging and dropping apps and connections. There is also a Code view, which shows the underlying CWL. Changes made in one view are immediately reflected in the other view so you can use whichever view is most convenient.

The App Info view allows you to see and set general information about the workflow, for example, the author, and a description of the workflow. This information will be available to anyone who uses the workflow or places it as a component in a larger workflow.

## Creating a workflow

To create a workflow, click  at the far right of the editor tabs, select Create a Workflow, then follow the instructions.

You can choose whether to create the workflow in your local workspace or in a platform project. You can also choose whether to use the older CWL sbg:draft-2 version, or the latest CWL v1.0 version. If you create a local workflow, you can choose whether to use YAML format (file extension.cwl) or JSON format (file extension .json). Platform workflows are always created as JSON.

__Note__: The platform does not yet allow you to edit CWL v1.0 workflows, although you can run them.

Read about [CWL formats and versions](Introduction-to-Rabix-and-Rabix-Composer#about-cwl-formats-and-versions) to decide which CWL file format and version to choose.

#### Editing a workflow

Click on a workflow in the navigation pane to open it in the workflow editor. Each open tool or workflow is shown in a separate tab. You can open and edit local workflows and also Platform workflows.

#### Adding apps to a workflow

To add an existing app (tool or workflow) to a workflow, in the navigation pane, select the app you want to add and drag it into the workflow editor.

#### Connecting apps in a workflow

To connect an output from one app to an input in another, hover over the output port on the first app and drag it to the input port you want to connect it to on the second app. As you start dragging, any other ports that are of the right type to accept the connection are shown in green.

Note that, to avoid clutter, Rabix Composer only shows mandatory ports in the workflow. You can click on the app node to see a full list of ports in the Object Inspector. From here, you can click the toggle to display any other ports you want to expose.

#### Adding workflow inputs and outputs

To define an input to the entire workflow, identify the app input node that you want to make into a workflow input. Hover over it and drag it to the left of the app node. This creates an workflow input as a node in the workflow editor.

Similarly, to define an output from the entire workflow, identify the app output node that you want to make into a workflow output. Hover over it and drag it to the right of the app node to create the workflow output as a node in in the workflow editor.

#### Deleting items

To delete an app, input, output or connection in the workflow, click to select the item you want to delete. Then press your backspace key.

If you delete an item by mistake, you can recover it by selecting __Edit > Undo__ (or __Cmd + Z__).

#### Setting item properties

To see and set more properties for an app node, workflow input or workflow output, click on the item. This displays additional information in the object inspector on the right hand side of the workflow editor.

The information shown in the object inspector depends on the item that has been selected. For example, if you select an input port, you will be able to specify the ID, and the data type. If you select a tool, you will see the tool inputs and parameters.
