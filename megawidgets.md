# ScrolledFrame
A simple (to use) scrolled frame implementation.
Two additional arguments are available:
* name (required)  
used for settings purposes
* scrollbars (optional)  
can be 'both', 'x', 'y', 'auto' or None

widgets can be packed, gridded or placed into this frame as they would for a normal frame, likewise this frame can be packed, gridded, placed or added (panedwindow, notebook) into a parent widget as normal.

# CollapsibleFrame
A simple collapsible frame.
a name must be provided for settings purposes.

widgets can be packed, gridded or placed into this frame as they would for a normal frame, likewise this frame can be packed, gridded, placed or added (panedwindow, notebook) into a parent widget as normal.  
By clicking on the label at the top of the frame the contents can be hidden or shown, an up or down arrow is used to display the collapsed state.

# CollapsibleScrolledFrame
Much the same as CollapsibleFrame, but the inner of the widget is a scrolled frame.

# ColourButton
A simple colour picker button, both represents the selected colour using the background and can be used to pick a colour by the user.

# LiveLogger
a logging widget, by default all data directed at sys.stdout (print) and sys.stderr (exceptions) are coppied into the text widget. this is hidden by default, when an error occurs a message box will ask the user if it should be displayed.
additional data can be sent to the logger with custom text config (colour, size etc)

# LogText
a logging widget, keeps track of the current view, if scrolled to end then will scroll with new content as it is added, otherwise will stay at the current viewpoint.