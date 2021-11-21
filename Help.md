# How to use the installer

![image](https://user-images.githubusercontent.com/22552131/142755845-14dca253-a978-4882-a2cb-3d8b3e6220d0.png)

## Basic Installation
1. Press the "..." button (1) and select your original copy of Mario Kart Wii (ISO, WBFS and Directory are supported)
2. Press "Install mod" (3) and voila ! The installer will do everything for you and output the patched ISO in the same directory as the original game.


## Customized Installation
Before pressing "install mod", you can select some option in the menu bar (2).

### Language
You can choose the language in the installer, the game itself will not be affected.

### Format
The output format for the game, you can choose between FST (Directory), ISO, CISO and WBFS.

### Track Configuration
Here you can configure the track themselves. The installer allow you to : 
- Select track based on their score (if not selected, they will be removed from the patched game)
- Sort track by name, author, MKWF's version, ...
- Highlight in light blue track from a specific version

### Advanced
"Use debug mode" allow you to enable the performance monitor and show information about the track while playing (checkpoint, position, ...)

"MyStuff" allow you to select a directory that will be used to patch some file of your choice. They work in the following way : 
- Files in the game with the same name as the one on the root of the MyStuff directory will be replaced by the MyStuff one.
- If the MyStuff file is not in the root, they will be copied in the same location in the game (for example, a file in the MyStuff located in "./Scene/UI" will be copied in the game at the same location only)
- Only after copying the MyStuff files, the installer will install the mod.