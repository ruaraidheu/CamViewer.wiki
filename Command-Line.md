There are several command line args that you can use. You can't run multiple commands at once.

# configpath

Sets the path of the application config files.

Has aliases of path and config can accept an argument of whole path.

## Subcommands:

### folder

Sets the directory name of the path.

Has alias of path.

### filename

Sets the name of the config files.

Has aliases of name and file.

## Examples:

"Cam Program.exe" configpath C:\CamViewer\config.config

"Cam Program.exe" path C:\CamViewer\config.config

"Cam Program.exe" config C:\CamViewer\config.config

"Cam Program.exe" configpath -folder C:\CamViewer

"Cam Program.exe" configpath -path C:\CamViewer

"Cam Program.exe" configpath -filename config.config

"Cam Program.exe" configpath -file config.config

"Cam Program.exe" configpath -name config.config

"Cam Program.exe" configpath -folder C:\CamViewer -name config.config

# loadv1

loads the latest version 1 form.

## Examples:

"Cam Program.exe" loadv1

# loadv2

Loads the latest version 2 form, this is the same as the default form.

## Examples:

"Cam Program.exe" loadv2

# crash

Causes and unhandled exception with several inner exceptions.

## Examples:

"Cam Program.exe" crash