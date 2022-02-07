# Using MKWF-Install for your own project
If you want to use this program for your own mod, there's no problem ! You can create your own Pack with this tutorial.

## CT_Config
./ct_config.json is one of the most important file in the project : it contains information about the mod version and all the tracks.

### Track Structure
First, you need to know how track are represented :
```python
TRACK_STRUCTURE = {
  # absolutely needed :
  "sha1": (string) track's sha1,

  # recommanded :
  "name": (string) [default: " "] name of the track, 
  "music": (string | int) [default: "T11"] track's music slot, 
  "special": (string | int) [default: "T11"] track's property slot,
  "author": (string | list of string) [default: "Nintendo"] track's author(s), 
  "tags": (list of string) tags list, can be anything ("Retro", "Wii U", "3DS", "Blue", "Purple", ...),

  # other : 
  "score": (int) [default: -1] track's score (used by MKWFaraphel),
  "warning": (int) [default: 0] track's warning level : 1 is low, 2 is high, 3 is dolphin only,
  "since_version": [string | int] since which version of the mod this track is available, 
  "track_version": [string] track's version,
  "weight": (int) [default : 1] track's weight (a track with a weight of 7 will be duplicated 7 times),
  "group": (list of TRACK_STRUCTURE) track group members : if this track is selected, one of its member will be used instead randomly

  # you can add your own parameter to a track, but it will be ignored.
}
```

Here is an example with 8-Bit Way from MKWFaraphel :
```json
{
    "name":"8-Bit Way",
    "author":[
        "CarryOn",
        "Whipinsnapper"
    ],
    "special":"T11",
    "music":"T11",
    "score": 2,
    "since_version":"0.8",
    "sha1":"485ffdc676e646f70aa811a365be37617e2be567",
    "version":"v1",
    "family":8247,
    "tags":[
        "CT Jam"
    ]
}
```
- Music and special slot can be written in the "T11", "137" or "gPB" format

### Cup structure 

Cup are represented like this :
```python
CUP_STRUCTURE = {
  "name": (string) cup's name,
  "tracks": (list from 0 to 4 TRACK_STRUCTURE)
}
```

Example with the cup "Switch1" from MKWFaraphel:
```json
{
    "name":"Switch1",
    "locked":false,
    "tracks":[
        {
            "name":"Excitebike adventure",
            "sha1":"e782de12471731e9bb155eea6872cd5b2303357d",
        }
    ]
}  
```
If the cup is not full (tracks list is less than 4 tracks) than it will be filled with the default track (see ct_config structure)

***

### ct_config.json structure
the ct_config structure is the following : 
```python
CTCONFIG_STRUCTURE = {
  "version": (string) mod's version,
  "name": (string) mod's name,
  "nickname": (string) [default: copy "name" value] mod's nickname,

  "game_variant": (string) [default: "01"] mario kart wii are identified by RMCxYY where x is the region and YY the "game variant",
  "region": (int) region used by your mod for wiimmfi,
  "cheat_region": (int) region used by your mod for wiimmfi if the track selection tools have been used to modify the installation,
  "prefix_list": (list of string) list of track tags that correspond to a prefix ("Wii U", "3DS", ...), 
  "suffix_list": (list of string) list of track tags that correspond to a suffix ("Boost", "Day", "Night", ...),
  "tags_color": (dict {string: string}) dict associating all tags to a color ({"Wii U": "green", "3DS": "red, ...}),
  "tag_retro": (string) [default: "Retro"] tag used to determinate if a track is new for the "random: new track" option in the random cup,
  "default_sort": (string) [default: "name"] track property that will be used to automatically sort the tracks,
  "add_original_track_prefix": (boolean) [default: true] should the original track get their respective prefix,
  "swap_original_order": (boolean) [default: true] this option make the original cup layout looks like the original mkwii one,
  "keep_original_track": (boolean) [default: true] should the original track be keeped or removed,
  "enable_random_cup": (boolean) [default: true] should the random track cup be enabled,

  "default_track": (TRACK_STRUCTURE) default track used to fill non-complete cup,
  "cup": (list of CUP_STRUCTURE) list of cups,
  "tracks_list": (list of TRACK_STRUCTURE) list of unorganized tracks,
  "arenas": (list of TRACK_STUCTURE) list of arenas
}
```
for every TRACK_STRUCTURE, you have to place the tracks file in the .wu8 format (same as .wbz but with .wu8 extension) and put them in the track folder. For the program to find your track, you have to rename the file "track's sha1.wu8"

## cup_icons
If you want to have custom cup icon, put them in the cup's icons.
The default cup use mushroom.png, shell.png, flower.png, banana.png, star.png, leaf.png, special.png and lightning.png.
The random cup use random.png
For your own cup, use the name you gave them in their definition followed by .png

If a cup don't have icon (for example there is no Switch.png for the Switch cup), a default track icon will be generated with the font [Super Mario 256](https://www.dafont.com/fr/super-mario-256.font)

## ./file_structure.json
This file contains information about which "subfile" should be replaced in the game.

You can define which game file should be replaced by which installer file. Syntax : 
- `"game file path": "installer file path"` -> game file will be replaced by the installer file (in the ./file/ directory)
- `"game directory path": "installer file path"` -> the file in the game directory with the same name as the installer file will be replaced by it.
- `"game file path.szs": { "szs file path": "installer file", ...}` -> if the file have .szs extension, you can replace the "subfile" inside by the installer file. You can use "game file path" or "game directory path" syntax inside 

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

## File Process

### bmg extra processing
You can add / modify text by using file_process. A bmg modifier looks like this :
```python
PROCESS_BMG_STRUCTURE = {
  "mode": ("overwrite_id" | "replace_text") choose the way the text will be replaced,
  "language": (list of string) [default: all language] letter of the language(s) that will receive(s) this modfication,
  "data": {
    # if "overwrite_id" : 
    "0x1053": "new text" # the text at the id "0x1053" will be replaced by "new text",

    # if "replace_text" : 
    "Main Menu": "test" # all "Main Menu" text will be replaced by "test"
    # Note : the installer offer some "macro" to autocatically replace some value that could change : 
    "Main Menu": "{MOD_NICKNAME} v{MOD_VERSION} {MOD_CUSTOMIZED}"
    # Here, all "Main Menu" text will be replaced by the value corresponding to the macro. For MKWFaraphel, this would result in
    # "MKWF vX.XX (custom)" if the track selection option have been used or "MKWF vX.XX" if not
  }
}
```

## img generator
You can also generate some simple image with the images generator :
```python
PROCESS_IMGLAYER_STRUCTURE = {
  "type": ("image" | "text" | "color") type of the layer
  <TODO>
}

PROCESS_IMGGENERATOR_STRUCTURE = {
  "width": (int) image's width,
  "height": (int) image's height,
  "format": (string) [default: "RGB"] image's format,
  "color": (list of int) [default: (0, 0, 0)] image's default color,
  "layers": (list of PROCESS_IMGPLAYER_STRUCTURE) generator layer
}
```
Note : all image generator are associated to the result image path in the ./file_process.json file

## ./file_process.json
Here how everything assemble in the file_process.json file :
Syntax : 
```
{
  "bmg": (list of PROCESS_BMG_STRUCTURE),
  "img_generator": (dict of image path associated with PROCESS_IMGGENERATOR_STRUCTURE),
  "img_encode": (dict of image path associated with PROCESS_IMGENCODE_STRUCTURE),
  "placement": (dict of directory identifiant associated with their directory path)
}
```
<TODO>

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
