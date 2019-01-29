### Navigate this page:

1. [Loading the Module](#Loading-the-Module)
1. [Installing a dictionary](#Installing-a-dictionary)
1. [Basic Usage](#Basic-Usage)
1. [Clipboard Support](#Clipboard-Support)
1. [Module Configuration](#Module-Configuration)
    * [Spell Checker Settings](#Spell-Checker-Settings)
    * [Quick Launcher Settings](#Quick-Launcher-Settings)

# Loading the Module

After you have installed the spellchecker module (package **_**moksha-module-spellchecker**_** in the [Bodhi Linux](https://www.bodhilinux.com/) repos), you must load the module.

Right click an empty spot on your Desktop and in the Main Menu go to _**Settings**_ and click on **_Modules_**.

In the _**Module Settings**_ Dialog that opens, click on the _**Launcher**_ Tab at the top and select _**Spell Checker**_ as pictured below:

<p align="center">
  <br />
  <img src="https://i.imgur.com/yXOZfIL.png" alt="Module Settings">
  <br />
</p>

Click _**Load**_ and then _**Close**_. The Module is now loaded and available for usage.

# Installing a dictionary

This module, by default, uses the program [GNU Aspell](http://aspell.net/) to provide the spelling suggestions. It can also be configured to use another application [hunspell](http://hunspell.github.io/). More on that latter.

Ensure that you have aspell as well as an aspell dictionary installed. In Bodhi Linux, installing _**moksha-module-spellchecker**_ installs aspell but does not install any dictionaries. Use whatever tools you are comfortable with to install the aspell dictionary you wish. For the purposes of this guide I will be using the apt command and the default Bodhi terminal, terminology. If you don't use Bodhi and/or prefer another terminal open what ever terminal you are comfortable with. If your are unsure of the name of the dictionary you wish to install, don't worry. 

<p align="center">
  <br />
  <img src="https://i.imgur.com/85RoG9U.png" alt="Module Settings">
  <br />
</p>

From your Menu, open terminology (Menu ➝ Applications ➝ System Tools ➝ Terminology).

If you are unsure of the name of the dictionary you wish to install, type:

`sudo apt install aspell-`

Now hit the Tab key twice. Bashes auto-completion feature will provide a list of all aspell packages which start with **aspell-**, as pictured above. (Note: _I am assuming you use Bash are your shell as is the default in Bodhi and most Linux distros_). 

These are all the dictionaries provided for aspell in Ubuntus repo and available to Bodhi users. Now complete the package name on the command line. Pictured above, I have chosen the English dictionary, aspell-en. If you are unsure what aspell package provides the dictionary for the language you need either search for it on the internet or ask on our [Forums](https://www.linuxquestions.org/questions/bodhi-92/).

# Basic Usage

To use, open Moskha's Quick Launcher. It can be opened from the menu or from several key board shortcuts by default in Moksha (_**ALt-Esc**_ or _**Ctrl-Alt-Space**_)

Now type 's ' without the single quotes. Be sure to include the space! The string 's ' is known as the trigger string and it is this sequence of characters that calls the spell checker plugin. We will see latter that this string can be changed to whatever you wish. 

The prompt will change to a colon, indicating the Spell Checker plugin is active. Type the word you wish spelling suggestions for, as best you can spell it. A spelling suggestions list will appear as you type :)

<p align="center">
  <br />
  <img src="https://i.imgur.com/WSQErOl.png" alt="Screen Shot">
  <br />
</p>

# Clipboard Support

_coming soon_

# Module Configuration

This module has two different configurations. The first allows one to set which app to use as the dictionary, either _aspell_ or _hunspell_ and further allows one to change the language the dictionary is using. The second is a configuration of the Quick launcher itself. The latter includes enabling or disabling the module, changing the trigger string which executes the spell checker and more.

## Spell Checker Settings

<p align="center">
  <br />
  <img src="https://i.imgur.com/yMfvFcd.jpg">
  <br />
</p>

## Quick Launcher Settings

_coming soon_



