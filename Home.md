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