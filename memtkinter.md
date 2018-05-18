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