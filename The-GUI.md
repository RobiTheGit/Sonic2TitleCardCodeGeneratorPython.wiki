# Main GUI:

Main GUI when you start up the app

![GUI](https://user-images.githubusercontent.com/94720060/213896445-be8feec3-d89e-4154-b879-81a59b4ab9d8.png)

So, let's go over each of the parts of the GUI.

## The input bar. 

Type a level name in here to make the title-card generator make. Note it can only use A-Z and Spaces

![Input](https://user-images.githubusercontent.com/94720060/213896508-dfb84a13-df34-45c0-a64e-56fc1cf63055.png)

## Generation Button. 

This is used after you type in a level name, otherwise you get an error.

![Generate](https://user-images.githubusercontent.com/94720060/213896576-810fae1e-1306-47f7-846f-9f4834a39c8c.png)

![GenerateAfterText](https://user-images.githubusercontent.com/94720060/213896571-df69a336-2b87-4065-bb7b-061fc0ceb2fe.png)

## Titlecard Letters Button. 

This will generate the code for the code for telling the game what letters to load

![TitlecardLetters](https://user-images.githubusercontent.com/94720060/213896639-e18d121a-2e92-450a-976d-65fcfbd4849e.png)

![titlecardletterswindow](https://user-images.githubusercontent.com/94720060/213896640-d76635ad-5abf-4561-8cd7-ed62dfb9c1f1.png)

## About Button. 

Gives a little information about the project in a popup window.

![AboutButton](https://user-images.githubusercontent.com/94720060/213896677-e5c720c4-0212-47cd-8499-6a87bb2c78c2.png)

![About](https://user-images.githubusercontent.com/94720060/213896681-99763452-d96c-4aab-a845-caa44b3b54d5.png)

## Exit Button. 

Self Explanatory but exits the program

![Exit](https://user-images.githubusercontent.com/94720060/213896685-4d8731c2-ef12-4fca-91a8-2821bf228241.png)

## Output. 

After typing in a Level name and pressing the generate button, you will get the titlecard code

![Output](https://user-images.githubusercontent.com/94720060/213896740-8c96058e-df98-4c25-9f3a-c0bb13dfa195.png)

Even having debug makes some special results.

![OutputwDebug](https://user-images.githubusercontent.com/94720060/213896747-30c9afd7-12ad-4a65-8f8d-5f34ed2ea572.png)

# Errors:

![IndexesError](https://user-images.githubusercontent.com/94720060/213896339-3a0f1f19-7281-4fde-90d3-4ef0875646e1.png) 

You will get this error when you have too many unique characters on your titlecard, try making a name with less unique characters.


![MaxChars](https://user-images.githubusercontent.com/94720060/213896369-b462c408-97e2-4eaa-a5cb-4b58f70f2350.png)

You will get this error when you have over 16 or `0x10` letters in your titlecard, try to make a shorter level name.


![PositionOutOfBounds](https://user-images.githubusercontent.com/94720060/213896386-c739df79-8699-4c44-92f2-d730d88d31cf.png)

The titlecard mappings have a position too far to handle, try making a shorter level name, this can ocur even without hitting the `0x10` character limit.


![NoTitleCardToGenerate](https://user-images.githubusercontent.com/94720060/213896401-ad548596-9156-4426-a563-b88573518648.png)

No Valid Characters are there to generate into a titlecard.