# Using MKWF-Install for your own project
If you want to use this program for your own mod, there's no problem ! You just need to fork the project and read the following instruction.

## ct_config.json
./ct_config.json is one of the most important file in the project : it contains information about the mod version and all the tracks.

### Track Structure
```
TRACK_STRUCT = {
  "name": "<track name>", 
  "music": "<music slot>", 
  "special": "<special slot>", 
  "new": (boolean) <is this track new ?> , 
  "author": "<track creator(s)>", 
  "since_version": "<mod version since the track is here>", 
  "sha1": "<track sha1>",
  "score": (int) <track score>,

  // Optionnal
  "prefix": "<track prefix>",
  "suffix": "<track suffix>",
  "warning": (int) <warning level>,
  "note": "<note about the track>"
}
```
- Avoid more than one ' in the track name 
- Music and special slot can be written in the "T11", "137" or "gPB" format
- "new" should be false only is the map is a track from Nintendo 
- "_" in track name will be replaced by a space in the game, but it will be used to find track in ./file/Track-WU8 directory.
- Score can be between 1 and 3 stars, anything below or egal to 0 will show no star.
- Warning can be 0, 1 or 2. 0 is normal, 1 is minor bug (star will be orange), 2 is major bug (star will be red)
- You can put anything in the note section : the track version, lag, error, missing texture, ...
- Track prefix is often used for the original game of the track (WII U, CTR, ...)
- Track suffix is often used to specify a track version (Boost, Night, Day)

***

### ct_config.json structure
the ct_config structure is the following : 
```
{
  "version": "<mod version>",
  "cup": {
    "0": {
       "locked": false,
       "name": "<Cup Name>", 
       "tracks": {
         "0": TRACK_STRUCT,
         "1": TRACK_STRUCT,
         "2": TRACK_STRUCT,
         "3": TRACK_STRUCT,
       }
    }
    "1": ...
  },
  "tracks_list": [
    TRACK_STRUCT,
    TRACK_STRUCT,
    ...
  ]
}
```

with TRACK_STRUCT being the structure of a track, see above.
- version is the mod version
- "cup" section is to define track in a specific order, in specific cup.
- "track_list" section is to define track without specific cup, just add a track in the list and it will be available in the mod. If a automatically generated cup isn't full, empty track named "_" will fill the empty slot.
- "locked" is used by the installer to know if these tracks need to be ignored in the CTFILE.txt (default track and wiimm cup)

for every TRACK_STRUCT, you have to place the tracks file in the .wu8 format (same as .wbz but with .wu8 extension) and put them in the ./file/Track-WU8/ folder. For the program to find your track, you have to rename the file : PREFIX TRACK_NAME SUFFIX.wu8 (if prefix or suffix isn't used, ignore them and the space next to it.)

## ./file/cup_icon/
If you want to have custom cup icon, put them in this directory with the following name : 
- 0.png to 7.png : original cup icon (cup Mushroom, Banana, Shell, ...)
- 8.png : random track selection (aka Wiimm's cup)
- 9.png and next : custom cup icon.
- left.png and right.png : image used in the menu for the left and right arrow.

If a cup don't have icon (for example there is no 245.png for the cup 246), a default track icon will be generated in the font [Super Mario 256](https://www.dafont.com/fr/super-mario-256.font)

## ./fs.json
This file contains information about which "subfile" should be replaced in the game. "fs" stand for File Structure.

You can define which game file should be replaced by which installer file. Syntax : 
- `"\<game file path\>": "\<installer file path\>"` -> game file will be replaced by the installer file (in the ./file/ directory)
- `"\<game directory path\>": "\<installer file path\>"` -> the file in the game directory with the same name as the installer file will be replaced by it.
- `"\<game file path\>.szs": { "\<szs file path\>": "\<installer file\>", ...}` -> if the file have .szs extension, you can replace the "subfile" inside by the installer file. You can use "game file path" or "game directory path" syntax inside 

example 1 : 
```
{
  "Boot/": "savebanner.tpl",
  ...
}
```
This mean that GAME_DIRECTORY/files/Boot/savebanner.tpl will be replaced by INSTALLER_DIR/file/savebanner.tpl

example 2 : 
```
{
  "Race/Common.szs": {
    "/": "itemBoxNiseRtpa.brres",
    "/Effect/": "RKRace.breff"
  }
  ...
}
```
This mean that GAME_DIRECTORY/files/Race/Common.szs will be extracted, and inside it ./itemBoxNiseRtpa.brres will be replaced by INSTALLER_DIR/file/itemBoxNiseRtpa.brres, and ./Effect/RKRace.breff will be replaced by INSTALLER_DIR/file/RKRace.breff

example 3 : 
```
{
  "thp/*/*.thp": "video.thp",
  ...
}

This is a python glob selector, * mean any "file / directory". This will replace all file in all directory in GAME_DIRECTORY/files/thp/ by the file video.thp

example 4 : 
```
{
  "Scene/UI/*_E.szs": {
    "/message/Common.bmg": "Common_E.bmg", 
    "/message/Menu.bmg": "Menu_E.bmg"
  },
  ...
}
 
For every file that end with _E.szs in GAME_DIRECTORY/files/Scene/UI/, they will be extracted and then /message/Common.bmg will be replaced by ./file/Common_E.bmg, and /message/Menu.bmg by Menu_E.bmg.

Note: for the moment, installer file path should not have directory.

## ./convert_file.json
If you need to convert file to a specific format before replacing them in game file, you need to use this file.
Syntax : 
```
{
  "img": {
    "<image_file>": "<format and compression>",
    ...
  }
}
```
image_file is a file inside ./file/ directory, format and compression is the compression used. image_file last extension will be removed after conversion.

example : 
```
{
  "img": {
    "savebanner.tpl.png": "TPL.RGB565",
    "ct_icons.tpl.png": "TPL.CMPR"
  }
}
```
this will convert ./file/savebanner.tpl.png to ./file/savebanner.tpl with RGB565 compression, and convert ./file/ct_icons.tpl.png to ./file/ct_icons.tpl with CMPR compression.

## ./file/lpar-default.txt
This file is used to define some game parameter such a speed-o-meter, thundercould effect duration, ... see [LPAR (File Format)](http://wiki.tockdom.com/wiki/LPAR#use)

## ./file/img_desc/
This directory is used by the installer to create custom "boot wiimote warning" image.
see ./source/patch_img_desc.py

## ./source/definition.py
This file is a part of the source code, you can change GITHUB_REPOSITORY variable to your fork so that the installer check for update on your fork, and download track from your fork.

## ./version
This is a json-like file where you can find the installer version, his latest version download link and the updater link.
