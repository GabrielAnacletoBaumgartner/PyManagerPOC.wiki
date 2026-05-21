Welcome to the PyManagerPOC wiki!

To start the script, open its folder with VsCode and run press Ctrl+ShiftB.
This will clear the terminal and run python3 main.py on the terminal.

After you ran it for the first time, close the testGUI window. You MUST EDIT the .ini files:
PyManagerPOC.ini and ./instances/Default/config.ini

Inside PyManagerPOC.ini you will find an "instancesDir", an "instance" and a "dotSteam" parameter.

"instanceDir" defines the path to all Instances you make.
The "instance" parameter defines the current working instance. It also creates a new instance directory if it doesn't exist.
The "dotSteam" parameter defines the location of your ".steam" (where your steam is installed). On Arch based distros, this usually located in your home directory.

Inside config.ini (located inside the path defined in "instancesDir"), you will find "path", "prefix", "proton" and "mountdir".

Path is the game path, a.k.a. the directory where the game's .exe is located.
Prefix is, as the name suggests, the wine or proton prefix your game uses. In steam this is usually the directory inside compatdata named after the steam game id (the number shown in the steam store url).
Proton is the actual proton directory, where the proton you are using is installed.
mountdir is the place where the VFS will be mounted. I recommend leaving it as it is.

After editing each parameter, remember that the script treats mods as root mods, so if you have a mod whose files goes inside "Data", make sure to create a Data directory inside the mod directory and move all the files into it.