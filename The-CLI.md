So, lets say you don't want to use the GUI version for any reason, there is a CLI version of this program too.

**This version of the program is no longer supported**

# How To Use

Unlike the GUI, there are no popup errors, but there are two ways to run this, with arguments on the command line, or typing in the level name after you start the program, this can be done by setting the variable `argv` to `True`. 

With argvs: `python3 s2tcgCLI.py EMERALD` or `python s2tcgCLI.py EMERALD` depending on your system. The level name can also be formatted as `"EMERALD HILL"` if you want more than one word.

You can do this when you make the script exceutrable via `./s2tcgCLI.py "EMERALD HILL"`

But after you run it without arguments or you don't type in any arugments with `argv` set to `True`, you'll see this. 

![Screenshot from 2023-01-22 06-21-41](https://user-images.githubusercontent.com/94720060/213918368-98a91b96-2859-4219-8f08-e55199894c1c.png)

It'll ask if you want to export you title card

Then, you just type in your level name, and it is not exclusive to one word.

Then right after you press enter, it'll generate the title card.

![Screenshot from 2023-01-22 06-23-03](https://user-images.githubusercontent.com/94720060/213918442-89d22357-16dc-4ef8-a3c9-6be41c3bb6c3.png)

it gives you all the stuff, unlike the GUI which for the titlecard letters, you have to open a popup

Like The GUI version, there is a debug, in the code, set `debug` to `True`, it gives you the same stuff as in the GUI though.

![Screenshot from 2023-01-22 06-25-39](https://user-images.githubusercontent.com/94720060/213918575-2d38da30-b83f-4b24-85a3-354f0db959f3.png)