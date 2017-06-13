[[_TOC_]]

### Workflow editor layout

![Workflow editor screenshot](Images/Workflow editor screenshot.png)

This example shows a public workflow, __RSEM 1.2.31 Workflow With Star Aligner__, in the workflow editor.

__[1]__ Navigation pane tabs allow you to select from __My Projects__ and __Public Apps__. There is also a search box in this area, and for public apps (selected in this example), the option to group the apps by toolkit or by category.

__[2]__ Navigation pane showing (in this example) the public apps on the platform, grouped by toolkit.

__[3]__ Tabs for open workflows and tools.

__[4]__ Tabs for workflow editor views (__App Info__, __Graph__ and __Code__)

__[5]__ Commands available for platform apps (__Open on Platform__, __Save__ and __View Revisions__)

__[6]__ Workflow editor pane showing a public workflow from the platform, __RSEM 1.2.31 Workflow With Star Aligner__.

__[7]__ Object inspector for tool node __RSEM Prepare Reference__ in the workflow

__[8]__ Editor functions (![Plus icon](Images/Plus.png) iii to zoom in, ![Minus icon](Images/Minus.png) iii to zoom out, ![Fit image icon](Images/Fit image.png)iii to fit the image to the screen, ![Redraw layout icon](Images/Redraw layout.png) iii to redraw the layout and ![Cut icon](Images/Cut.png) iii to delete the selected item from the workflow).

__[9]__ Workflow status bar, showing the CWL version and the error state.

### Using the workflow editor

#### Editor modes

By default, the workflow editor opens in __Graph__ view, which shows a visual representation of the workflow and allows you to edit the workflow by dragging and dropping apps and connections. There is also a __Code__ view, which shows the underlying CWL. Changes made in one view are immediately reflected in the other view so you can use whichever view is most convenient.

The __App Info__ view allows you to see and set general information about the workflow, for example, the author, and a description of the workflow. This information will be available to anyone who uses the workflow or places it as a component in a larger workflow.

#### Creating a workflow

To create a workflow, click ![Plus icon](Images/Plus.png) iii at the far right of the editor tabs, select __Create a Workflow__, then follow the instructions.

You can choose whether to create the workflow in your local workspace or in a platform project. You can also choose whether to use the older CWL __sbg:draft-2__ version, or the latest CWL __v1.0__ version. If you create a local workflow, you can choose whether to use YAML format (file extension __.cwl__) or JSON format (file extension __.json__). Platform workflows are always created as JSON.

__Note__: The platform does not yet allow you to edit CWL v1.0 workflows, although you can run them.

Read about [CWL formats and versions](Introduction-to-Rabix-and-Rabix-Composer#about-cwl-formats-and-versions) to decide which CWL file format and version to choose.

#### Editing a workflow

Click on a workflow in the navigation pane to open it in the workflow editor. Each open tool or workflow is shown in a separate tab. You can open and edit local workflows and also Platform workflows.

#### Adding apps to a workflow

To add an existing app (tool or workflow) to a workflow, in the navigation pane, select the app you want to add and drag it into the workflow editor.

#### Connecting apps in a workflow

To connect an output from one app to an input in another, hover over the output port on the first app and drag it to the input port you want to connect it to on the second app. As you start dragging, any other ports that are of the right type to accept the connection are shown in green.

Note that, to avoid clutter, Rabix Composer only shows mandatory ports in the workflow. You can click on the app node to see a full list of ports in the object inspector. From here, you can click the toggle to display any other ports you want to expose.

#### Adding workflow inputs and outputs

To define an input to the entire workflow, identify the app input node that you want to make into a workflow input. Hover over it and drag it to the left of the app node. This creates an workflow input as a node in the workflow editor.

Similarly, to define an output from the entire workflow, identify the app output node that you want to make into a workflow output. Hover over it and drag it to the right of the app node to create the workflow output as a node in in the workflow editor.

#### Deleting items

To delete an app, input, output or connection in the workflow, click to select the item you want to delete. Then press your backspace key.

If you delete an item by mistake, you can recover it by selecting __Edit > Undo__ (or __Cmd + Z__).

#### Setting item properties

To see and set more properties for an app node, workflow input or workflow output, click on the item. This displays additional information in the object inspector on the right hand side of the workflow editor.

The information shown in the object inspector depends on the item that has been selected. For example, if you select an input port, you will see the ID, and the data type. If you select a tool, you will see the tool inputs and parameters.
