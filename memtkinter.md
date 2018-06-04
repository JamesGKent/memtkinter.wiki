# Tk
This is the root window, only one should exist within a script to avoid issues.

the extra arguments are:
* keytype  
this should be a constant from the pysettings library such as HKLM or HKCU or None
* filepath  
this should be a complete path to where a config file can be saved/loaded or None
* name  
this should be a unique name for your script/application

when this widget is destroyed it will attempt to save the current window geometry and the settings of any child widgets.

# Toplevel
This is to create addition windows.

the extra arguments are:
* name  
this should be a unique name for your script/application

When this widget is destroyed it will attempt to save the current window geometry and the settings of any child widgets.

# Frame
This is the same as a standard tkinter frame, but with a settings object that can be used to save and recall simple data.

# Canvas
This is the same as a standard tkinter canvas, but with a settings object that can be used to save and recall simple data.

# LabelFrame
This is the same as a standard tkinter labelframe, but with a settings object that can be used to save and recall simple data.

# PanedWindow
This adds sash position memory onto the standard PanedWindow, so the user can adjust the positions to suit their preference and have them automatically recalled when the app is opened again.

# CheckButton
If a name is provided then this widget will retain its ticked/unticked status between app starts.

# Entry
If a name is provided then this widget will retain its contents between app starts.

# Radiobutton
This is the one widget that is allowed (required) to share its name with other widgets in order to work.
If a group if radiobuttons are given the same name then the status of all readiobuttons (which is pressed) is retained between app starts.

# Scale
If a name is provided then this widget will retain its position between app starts.

# Text
If a name is provided then this widget will retain its contents between app starts.

# Spinbox
If a name is provided then this widget will retain its contents between app starts.
