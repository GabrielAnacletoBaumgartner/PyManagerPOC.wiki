Welcome to the PyManagerPOC wiki!

To start the script, open its folder with VsCode and run press Ctrl+ShiftB.
This will clear the terminal and run python3 main.py on the terminal.

After you ran it for the first time, close the testGUI window. You MUST EDIT the .ini files:
PyManagerPOC.ini and ./instances/Default/config.ini

Inside PyManagerPOC.ini you will find an "instancesDir" parameter, which defines the path to all Instances you make. And an "instance" parameter, which defines the current working instance.
Inside config.ini (located inside the path defined in "instancesDir"), you will find "path", "prefix", "proton" and "mountdir".

Path is the game path, a.k.a. the directory where the game's .exe is located.
Prefix is, as the name suggests, the wine or proton prefix your game uses. In steam this is usually the directory inside compatdata named after the steam game id (the number shown in the steam store url).
Proton is the actual proton directory, where the proton you are using is installed.
mountdir is the place where the VFS will be mounted. I recommend leaving it as it is.