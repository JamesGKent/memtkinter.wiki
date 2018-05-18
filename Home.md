# Welcome to the memtkinter wiki!

## What is memtkinter?
memtkinter is a wrapper around tkinter to implement widget memory.
Due to how python imports work this library and normal tkinter cannot be imported together.
memtkinter presents python 3 style tkinter imports, so if used under python2 the same imports can be used:
`import memtkinter as tk`  
`from memtkinter import messagebox`  
etc.

## Requirements
memtkinter only depends on [pysettings](https://github.com/JamesGKent/pysettings) and the tkinter library that is shipped with CPython.

## how do memtkinter widgets differ to tkinter widgets?
for the most part the widgets are the same as the standard widgets but with a settings object, this object can have new attributes attached to it to save and recall settings.
There are also some custom widgets in this library:
* CollapsibleFrame
* CollapsibleScrolledFrame
* ColourButton
* LiveLogger
* ScrolledFrame
