# mixins
the mixins are classes that add functionality to other tk widgets.

## MultiWidgetScrollbar
Is a class to allow a single scrollbar to scroll multiple widgets together
To use simply create an instance of the scrollbar:
`sb = MultiWidgetScrollbar(..., orient=tk.Vertical)`
then add all the relevant widgets to it:
'sb.add_widget(listbox)'

only scroll-able widgets can be added such as the canvas or listbox widgets.

## MultiColumnListboxScrollbar
This is a further specialization of the MultiWidgetScrollbar class that also keeps the selection in sync between listboxes. to add listboxes we instead use the method:
`sb.add_listbox(lb)'

This works with all the selection modes available on the listbox.