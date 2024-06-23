This section contains several guides helping you with common problems and tasks.

## Adding Alias Mappings


Configuring a VPinMAME alias for a VPX (Visual Pinball X) table involves a few steps to ensure that the alias is recognized and works correctly. Here's a step-by-step guide to help you set this up:

## Step 1: Identify and change the ROM
First, identify the ROM file associated with the VPX table. This ROM file is typically named something like "cGameName" in the VPX script and is used by VPinMAME to emulate the game's hardware.
Use the script editor and replace the "cGameName" value with the desired alias.

![image](https://github.com/syd711/vpin-studio/assets/1169826/37c42547-780b-4246-9a74-c709088bc2a7)

In this example, we set the alias for the AC/DC table to __acd_170hcPUP__.

![image](https://github.com/syd711/vpin-studio/assets/1169826/f9a96c06-b4ca-4af6-98ce-e25f440bdb31)


## Step 2: Create or Edit the Alias File
VPinMAME uses an alias file to map ROMs to aliases. This file is usually named VPMAlias.txt. Edit the file via the editor in the VPinMAME section:

![image](https://github.com/syd711/vpin-studio/assets/1169826/77e557a0-68fb-4160-abfc-eee45a6794e5)

Add the alias: You need to add a line to create an alias for your ROM. The format is __<ALOAS>,<ROM>__ where alias is the name you want to use, and ROM is the actual ROM file name.

For example, if your ROM file is named __acd_170hc__ and you want to create an alias __acd_170hcPUP__, you would add the following line:

__acd_170hcPUP,acd_170hcPUP__

Save the changes and close the editor.

## Step 3: Test the Table

Just to be sure all changes have been detected properly, ru a table scan to read the updated alias mapping and the updated table script.
In the VPinMAME section, you should see the updated alias mapping:

![image](https://github.com/syd711/vpin-studio/assets/1169826/5dd2ee74-dab8-4e0a-ace2-5607030e34b0)


Reload the table overview and run the table: Start the table in VisualPinballX and check if the ROM initializes correctly using the alias.
Check also if the optional PUPPack is still resolved correctly.

![image](https://github.com/syd711/vpin-studio/assets/1169826/f30eefbd-994a-4b0f-bb8d-f4999d909659)

