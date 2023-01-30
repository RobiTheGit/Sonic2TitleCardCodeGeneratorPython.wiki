So, lets say you don't want to use the GUI version for any reason, there is a CLI version of this program too.

# How To Use

Unlike the GUI, there are no popup errors, but there are two ways to run this, with arguments on the command line, or typing in the level name after you start the program, this can be done by setting the variable `argv` to `True`. 

With argvs: `python3 s2tcg.py EMERALD` or `python s2tcg.py EMERALD` depending on your system. The level name can also be formatted as `"EMERALD HILL"` if you want more than one word.

But after you run it without arguments, you'll see this. 

![Screenshot from 2023-01-22 06-21-41](https://user-images.githubusercontent.com/94720060/213918368-98a91b96-2859-4219-8f08-e55199894c1c.png)

You just type in your level name, and it is not exclusive to one word.

Then right after you press enter, it'll generate the title card.

![Screenshot from 2023-01-22 06-23-03](https://user-images.githubusercontent.com/94720060/213918442-89d22357-16dc-4ef8-a3c9-6be41c3bb6c3.png)

it gives you all the stuff, unlike the GUI which for the titlecard letters, you have to open a popup

Like The GUI version, there is a debug, in the code, set `debug` to `True`, it gives you the same stuff as in the GUI though.

![Screenshot from 2023-01-22 06-25-39](https://user-images.githubusercontent.com/94720060/213918575-2d38da30-b83f-4b24-85a3-354f0db959f3.png)

# Errors

![Screenshot from 2023-01-22 06-34-40](https://user-images.githubusercontent.com/94720060/213918649-6ddc46db-1131-4ac1-a8d7-66eb412d3758.png)

You will get this error when you have too many unique characters on your titlecard, try making a name with less unique characters.

![Screenshot from 2023-01-22 06-34-48](https://user-images.githubusercontent.com/94720060/213918651-3a8aa692-e2ce-45ce-84db-03fb08a42c87.png)

You will get this error when you have over 16 or `0x10` letters in your titlecard, try to make a shorter level name.

![Screenshot from 2023-01-22 06-34-56](https://user-images.githubusercontent.com/94720060/213918655-bc49aad7-bffd-42d1-b993-4a9ef8cc34bb.png)

The titlecard mappings have a position too far to handle, try making a shorter level name, this can ocur even without hitting the `0x10` character limit.

![Screenshot from 2023-01-22 06-35-05](https://user-images.githubusercontent.com/94720060/213918657-ea1096d3-fa16-4580-900b-60e11739d136.png)

No Valid Characters are there to generate into a titlecard.