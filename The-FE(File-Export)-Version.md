This is a version of Sonic 2 Titlecard Generator in python:

# Differences from any other version
* No output is in the terminal except for when you have no titlecard to generate
* You are technically required to use the argv input though the error exception is still here from the CLI

# How To Use

`python3 s2tcgFE.py EMERALD` or `python s2tcgFE.py EMERALD` depending on your system. The level name can also be formatted as `"EMERALD HILL"` if you want more than one word.

This does work still when made exceutable since you can use `./s2tcgFE.py "EMERALD HILL"`

It is not limited to the words EMERALD and HILL and is not case sensitive

Extra Variables are set the same way as in the CLI though `argv` can't be turned off since there is no variable handling that.

# Output

This program is different from the rest in the fact that t outputs the results into a file and appends it in to the end so you don't have to delete the file each time, and it won't overwrite the file each time you make a new titlecard

It will output the titlecard code if `debug` is set to `True`

the file in mention is `Titlecard.txt`