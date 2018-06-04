# Debounce
Due to how most keyboard drivers provide an autorepeat of keypresses the key press and release events are not "real" i.e. they are generated at every repeat, the Debounce class can be used to subclass with other controls to filter these false events.

To use:
```
class DebounceTk(Debounce, tk.Tk):
	pass
```
note the order of the arguments, the debounce class must be on the left.

This adds an optional debounce flag to all bind methods (bind, bind_all, bind_class) that defaults to true.
non keyboard events are left untouched (behave as they would have without this class) likewise with any bindings where the debounce flag is set to False.