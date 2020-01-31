# Introduction

This plugin supports a TaskList view containing a table with all the tasks found in the workspace files. There can be multiple types of tasks, and these are also user defined, which means everyone can choose the task tags the plugin will look for in the files, for example "FIXME", "IMPORTANT", "RED", etc.

# How to use

First of all, in the MANIFEST.MF the plugin needs to be added to the dependencies tab, also the "taskextension" extension needs to be added to the extension tab and activate the plugin in your plug-ins tab in PIDESCO's run configurations (as well as pidesco, the java editor, and the project browser).

After the "taskextension" has been added, multiple "tasktags" elements can be created which will be used to look for the tasks you personally want. To create new "tasktags" simply right-click on the extension and select new -> tasktag.
The element "tasktag" has two attributes:
* "tagname" - the plugin will search the workspace files comments for this particular name and create a task for it, it is case sensitive.
* "tagdescription" - this description will be used as a tooltip text for the tasktag you created.

After the extension has at least one "tasktag" to look for, it will populate the table with tasks with that "tasktag"'s "tagname" attribute.

# Example

In this example the extension "taskextension" has already six "tasktag" elements, which means the plugin will look for comments in the workspace files with those elements "tagname".
The element selected in the image bellow has the "tagname" : "FIXME" and the "tagdescription" : "Fix this code", so the plugin will look for "FIXME" comments and add them to the tasklist view.

The image bellow describes the extension tab:

![](https://i.imgur.com/33AZbOd.png)

In the next image we can see all the tasks found in the workspace files with the specified "tagnames" and populated in a table. If one of the tasks is doubleClicked with the mouse then it will open the file where the task is located. There are also buttons on the top of the table which can be used to only show the selected tag in the table, for example, if the tag "FIXME" is clicked then the table will only show "FIXME" tasks.

Note: there are no tasks "CLEAN" and "IMPORTANT" because there weren't found any comments with that "tagname". 

![](https://i.imgur.com/0hz7KSR.png)

