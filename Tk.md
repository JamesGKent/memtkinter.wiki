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