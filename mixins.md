# mixins
the mixins are classes that add functionality to other tk widgets.

## Debounce
Due to how most keyboard drivers provide an autorepeat of keypresses the key press and release events are not "real" i.e. they are generated at every repeat, the Debounce class can be used to subclass with other controls to filter these false events.

To use:
```
class DebounceTk(Debounce, tk.Tk):
	pass
```
note the order of the arguments, the debounce class must be on the left.

This adds an optional debounce flag to all bind methods (bind, bind_all, bind_class) that defaults to true.
non keyboard events are left untouched (behave as they would have without this class) likewise with any bindings where the debounce flag is set to False.

## MultiWidgetScrollbar
Is a class to allow a single scrollbar to scroll multiple widgets together
It's not truly a mixin.  
To use simply create an instance of the scrollbar:
`sb = MultiWidgetScrollbar(..., orient=tk.Vertical)`
then add all the relevant widgets to it:
'sb.add_widget(listbox)'

only scroll-able widgets can be added such as the canvas or listbox widgets.

## MultiColumnListboxScrollbar
This is a further specialization of the MultiWidgetScrollbar class that also keeps the selection in sync between listboxes. It's not truly a mixin.  
To add listboxes we instead use the method:
`sb.add_listbox(lb)'

This works with all the selection modes available on the listbox.