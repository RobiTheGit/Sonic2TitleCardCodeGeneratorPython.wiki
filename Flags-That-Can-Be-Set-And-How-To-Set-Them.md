# Differences between GUI and CLI
To set flags in the GUI version, there are just ticks for them (and only one since debug is the only one), but in the CLI, you must go into the code and turn them from `False` to `True`

## **Flags That Shouldn't Be Changed**
Firstly, I should mention that there are many flags set in the code that make the titlecard generation work, any flag that isn't mentioned below shouldn't be changed.
Ones you can change:
`debug`

## `debug` defualt `False`
In the GUI there is a tickbox for it called "See Debug Info", turn on that tick and you will see the debug info

For the CLI though, it is slightly more difficult since you have to open the code and on the line that'd say `debug = False` change it to `debug = True` 

You may wonder what has happened to `argv`, it doesn't exist anymore as you can now use it's function, being able to write the title card name in the command line, by default

Note: `debug` is now called `DebugFlag`