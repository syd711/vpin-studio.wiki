This section contains several guides helping you with common problems and tasks.

## Adding Alias Mappings

TODO chatgpt generated, needs rework

Configuring a VPinMAME alias for a VPX (Visual Pinball X) table involves a few steps to ensure that the alias is recognized and works correctly. Here's a step-by-step guide to help you set this up:

## Step 1: Identify the ROM
First, identify the ROM file associated with the VPX table. This ROM file is typically named something like game.rom and is used by VPinMAME to emulate the game's hardware.

## Step 2: Create or Edit the Alias File
VPinMAME uses an alias file to map ROMs to aliases. This file is usually named vpinmame.ini or similar. Here's how to create or edit it:

Locate the vpinmame.ini file: This file is usually located in the VPinMAME directory, which is typically something like C:\Visual Pinball\VPinMAME.

Open the vpinmame.ini file: Use a text editor like Notepad to open the file.

Add the alias: You need to add a line in the [Alias] section to create an alias for your ROM. The format is alias=ROM, where alias is the name you want to use, and ROM is the actual ROM file name.

For example, if your ROM file is named game.rom and you want to create an alias myalias, you would add the following line:

ini
Copy code
[Alias]
myalias=game
If the [Alias] section does not exist, you can create it by adding [Alias] at the end of the file and then adding your alias underneath it.

## Step 3: Configure the VPX Table
Now, you need to configure your VPX table to use the alias you created:

Open Visual Pinball X (VPX).

Load your table: Open the table you want to configure.

Open Table Script: Go to Script from the Table menu or press F11 to open the table's script.

Find the ROM initialization line: Look for a line in the script where the ROM is initialized, typically using a line like this:

vbscript
Copy code
GameName = "originalromname"
Replace with alias: Replace originalromname with your alias. Using our previous example, it would look like this:

vbscript
Copy code
GameName = "myalias"
Save the table: Save the script and then save the table.

## Step 4: Test the Table
Run the table: Start the table in Visual Pinball X and check if the ROM initializes correctly using the alias.

Check for errors: If there are any errors, ensure that the alias is correctly configured in the vpinmame.ini file and that the table script is correctly referencing the alias.

## Example
Here’s a complete example assuming:

The ROM file is spidermn.rom
You want to create an alias spiderman
Step 2: Edit vpinmame.ini

ini
Copy code
[Alias]
spiderman=spidermn
Step 3: Edit VPX Table Script

vbscript
Copy code
GameName = "spiderman"
By following these steps, you should be able to configure a VPinMAME alias for a VPX table successfully. This alias allows you to manage ROMs and table configurations more flexibly, especially when dealing with multiple versions or custom setups.