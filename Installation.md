1. [Installation in Bodhi Linux](#Installation-in-bodhi-linux)
1. [Other distros](#Other-distros)
1. [Aspell Language Dictionaries](#Aspell-Language-Dictionaries)
1. [Installing Hunspell](#Installing-Hunspell)

# Installation in Bodhi Linux

In Bodhi, installing this module along with an English dictionary is as simple as:

`sudo apt install moksha-module-spellchecker aspell-en`

# Other distros

Don't use Bodhi, but still use Moksha? Then unless this module has been packaged for your distro, I am afraid you are going to have to compile it from the source code. See our [README.md](https://github.com/rbtylee/launcher-spellchecker/blob/master/README.md) file for information on that.

>_The rest of this guide will be assuming you are using Bodhi or at least another _Debian_ or _Ubuntu_ derived distro and are using Bash as your default shell. If this is not true for you, you need to adjust the commands given below and the instructions to your distro and/or shell._

# Aspell Language Dictionaries

This module, by default, uses the program [_GNU Aspell_](http://aspell.net/) to provide the spelling suggestions. It can also be configured to use another application [_hunspell_](http://hunspell.github.io/). More on that [latter](https://github.com/rbtylee/launcher-spellchecker/wiki/Module-Configuration).

Ensure that you have aspell as well as an aspell dictionary installed. In Bodhi Linux, installing _**moksha-module-spellchecker**_ installs aspell but does not install any dictionaries. Use whatever tools you are comfortable with to install the aspell dictionary you wish. For the purposes of this guide I will be using the apt command and the default Bodhi terminal, terminology. If you don't use Bodhi and/or prefer another terminal open what ever terminal you are comfortable with. If your are unsure of the name of the dictionary you wish to install, don't worry. 

<p align="center">
  <br />
  <img src="https://i.imgur.com/85RoG9U.png" alt="Module Settings">
  <br />
</p>

From your Menu, open terminology (Menu ➝ Applications ➝ System Tools ➝ Terminology).

If you are unsure of the name of the dictionary you wish to install, type:

`sudo apt install aspell-`

Now hit the Tab key twice. Bashes auto-completion feature will provide a list of all aspell packages which start with **aspell-**, as pictured above.

These are all the dictionaries provided for aspell in Ubuntus repo and available to Bodhi users. Now complete the package name on the command line. Pictured above, I have chosen the English dictionary, aspell-en. If you are unsure what aspell package provides the dictionary for the language you need either search for it on the internet or ask on our [Forums](https://www.linuxquestions.org/questions/bodhi-92/).

# Installing Hunspell

If you are planning on using hunspell, naturally it also needs installed. 

>    _This step is optional if you have no need of hunspell or any of it language dictionaries._

The command below install hunspell and the American English language dictionary.

`sudo apt install hunspell hunspell-en-us `

If you wish to see all hunspell dictionaries use the same tab completion trick as we used earlier to see a complete list.

<p align="center">
  <br />
  <img src="https://i.imgur.com/mbR2oSj.jpg" alt="Module Settings">
  <br />
</p>
