# Frame
This is the same as a standard ttk frame, but with a settings object that can be used to save and recall simple data.

# LabelFrame
This is the same as a standard ttk labelframe, but with a settings object that can be used to save and recall simple data.

# Notebook
This is the same as a standard ttk notebook but with active tab memory, the active tab will be restored upon app start.
(not yet implemented)

# Panedwindow
This adds sash position memory onto the standard PanedWindow, so the user can adjust the positions to suit their preference and have them automatically recalled when the app is opened again.

# CheckButton
If a name is provided then this widget will retain its ticked/unticked status between app starts.

# Entry
If a name is provided then this widget will retain its contents between app starts.

# Combobox
This widget will remember its contents/selection upon app restart.

# Radiobutton
This is the one widget that is allowed (required) to share its name with other widgets in order to work.
If a group if radiobuttons are given the same name then the status of all readiobuttons (which is pressed) is retained between app starts.

# Scale
If a name is provided then this widget will retain its position between app starts.

# LabeledScale
If a name is provided then this widget will retain its position between app starts.