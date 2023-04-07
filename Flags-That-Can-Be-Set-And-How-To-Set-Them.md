# Differences between GUI and CLI
To set flags in the GUI version, there are just ticks for them (and only one since debug is the only one), but in the CLI, you must go into the code and turn them from `False` to `True`

## **Flags That Shouldn't Be Changed**
Firstly, I should mention that there are many flags set in the code that make the titlecard generation work, any flag that isn't mentioned below shouldn't be changed.
Ones you can change:
`debug`
`argv`

## `debug` defualt `False`
In the GUI there is a tickbox for it called "See Debug Info", turn on that tick and you will see the debug info

For the CLI though, it is slightly more difficult since you have to open the code and on the line that'd say `debug = False` change it to `debug = True` 

## `argv` **_(CLI Exclusive)_** defualt `False`
This flag lets you use arguments to set the title-card name instead of typing it in manually after you run the program.

 For the sake of keeping this simple though, I am going to quote my own writing in the CLI page here.
> With argvs: `python3 s2tcgCLI.py EMERALD` or `python s2tcgCLI.py EMERALD` depending on your system. The level name can also be formatted as `"EMERALD HILL"` if you want more than one word.

The quotes will delete themselves, but you'll still get the proper title card code.