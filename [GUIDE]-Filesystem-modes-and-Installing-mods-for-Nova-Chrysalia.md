# About Packed and Unpacked Filesystem modes

## Packed mode
The actual game's data files are stored in the BIN files present in the game's respective data folder. the game loads these files inside these BIN files during runtime and we call this Filesystem as **Packed mode**. 

This is the default filesystem for these games and to install a mod for this filesystem, you will have to patch in your modified files into the BIN file with the help of few patching tools. the patching has to be done carefully or you risk corrupting the BIN file, making it unload able by the game and that in turn causes the game to crash. 

There is also a 2gb maximum file size limit for these BIN files and you would have to ensure that your modded files don't end up increasing the size of the BIN file even a byte more than 2gb. if the size increases and goes over that limit, then the BIN file is corrupted and the game will be unable to load your modified file and will crash.

Uninstalling a single mod would end up removing all of your installed mods which would end up requiring you to re install all of the mods that you had installed before.

A lot of mods made for these game's were made with the Packed filesystem mode in mind and this was the case until Nova Chrysalia came along. 

## Unpacked mode

Nova Chrysalia has a function that allows you to run any of the games from the FFXIII trilogy in a Unpacked filesystem mode. 

This Filesystem mode eliminates the need to patch in mod files into the BIN files and makes the game load these mod files without patching them into the BIN files. this paired with Nova's _ModPack Manager_ feature, makes managing multiple mods a lot more easier. 


# Types of Nova mods
There are mainly two types of Mods that are made to work with Nova Chrysalia's Unpacked filesystem mode function. 
* Mod files that are packed in a .ncmp file format which has to be installed through Nova and
* Mod files that modify or replace the unpacked game files which only work when the game is running in **Unpacked mode**. 
  you will find this type of mods linked in this [Discord server](https://discord.gg/mvqaETHjbh) in the **#releases** channel

All of these mods will require the game data to be Unpacked and will only work if the game is launched through Nova, with the Filesystem set to **Unpacked Mode**.

***
# Installing an NCMP mod
Here is a demo which will help in identifying and installing a .ncmp mod file with Nova.


1. Download the Core mods.zip file from the **#announcements** channel in the [Discord server](https://discord.gg/mvqaETHjbh).

2. Extract the zip file that you downloaded and you will get lots of .ncmp files. take notice of the filenames and you will see the short names that is used to refer to the games from the FFXIII trilogy. 

By the way this was discussed in the **Setting up the Nova Chrysalia Mod manager** guide page and if you are coming here from that page, then this should make sense immediately. 

3. We will install an relatively simple mod for this demo. an mod for LIGHTNING RETURNS: FINAL FANTASY XIII that will change the in game button prompts to PS3 button Prompts. 
Make sure that you have the LIGHTNING RETURNS: FINAL FANTASY XIII game data unpacked and setup with Nova before proceeding any further. 

4. In Nova Chrysalia mod manager, click on the _ModPack Manager_ tab at the top. then click on the **Add ModPack** option.

5. In the small window, navigate to the folder where the ncmp files are present and double click on the **[FFXIII-LR] PS3 Button Prompts** file. doing this will add the mod to the mod list and you will have to double click on the mod from this list to select it.

6. Once you see the preview image of the mod appear on the right side, click on the **Install Mod** option and you will be prompted whether to install the mod or not. 
click Yes and wait for the Installation successful prompt to appear. if that prompt appears then the mod has installed correctly. 

7. Now click on the **Game Launcher** section and ensure that the Filesystem option is set to Unpacked. in the first row, set the dot to Final Fantasy XIII: Lightning Returns and then click on the Launch Game option. 

8. This should launch the game with the PS3 buttons now replacing the default in game buttons


With this I hope you now have an understanding of how to install an .ncmp mod with Nova. Summing it up you add an .ncmp mod file to Nova through the **Add ModPack** option in the _ModPack Manager_ tab and once its added you select it and then install it.

Now some of the mods won't have the short name of the respective game in their filename, making it difficult to identify which game it belongs to in the FFXIII trilogy. In this case you will have to read the mod creator's instructions on which game their ncmp mod file works on.