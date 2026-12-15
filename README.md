# SHOWER
Shower is an Image viewer for Atari Falcon that I first released in the middle of the 90's. This is an updated version with some bugfixes and the additions of the QOI and Q16 file support.



HARDWARE REQUIREMENTS
---------------------

Shower needs a Falcon 030 to run. It works on both RGB and VGA-monitors. It should work without problems on accelerated Falcons, but will probably get problems with graphics-cards. Resolution enhancers like Blow Up should work without a problem though.




HOW TO USE SHOWER
-----------------

Drag and drop your picture onto SHOWER.TTP, alternatively run it from the command line with the file to display as the only parameter.

If something goes wrong (not enough memory, corrupt file, unsupported file format etc.) Shower will (hopefully) quit back to the desktop. 

If everything goes ok you will see the picture within some seconds (or fractions of a second if its a small picture). If the picture is bigger than the screen you can scroll around it using the mouse or cursor-keys. Press left mouse button to change resolution. A press on the right mouse button quits Shower.




FUNCTIONS
---------

#### Scroll around
Using the Cursor Keys or by moving the Mouse you can scroll around the picture if it is larger than the screen.

#### Change resolution
With + and - on the numeric keypad you can change the resolution between low- and hires. A press on the left mouse key will do the same. You can't switch to hires if the picture is displayed in True-Color-Mode
and you are using a VGA-monitor.

#### Colormode/Black & White
Use F1 to switch between color and B/W-display. Does not work in True Color.

#### Bordercolor
If the picture is smaller than 640x480 you will get a border around it. This border is normally drawn in the darkest color found in the palette (normally black). By pressing F2 you can switch between a dark or bright
border.

#### Binary Dump
By pressing Control + Alternate + F10 you will save down a binary dump of the picture. The picture data will be called SAVEDPIC.BIN and placed in the current directory (either Top Window or the directory of Shower,
depending on desktop settings). A file called SAVEDPIC.PAL is also created and contains a binary dump of the palette (from address $ffff9800). Finally a file called SAVEDPIC.TXT is created that describes the binary
dump (X-resolution, Y-resolution and amount of colors).




SUPPORTED FILEFORMATS
---------------------

Shower (more or less) supports the following file formats. At least I claimed it did back in 1995 but honestly I don't remember if I was able to test them all, so take this list with a grain of salt.

| Extension      | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| .ART           | Art Director                                                 |
| .BMP           | PC-Bitmap (with numerous limitations and bugs)               |
| .DOO/.MUR      | Doodle/Object Editor Mural (same file format)                |
| .GIF           | Compuserve Graphics Interchange Format                       |
| .IFF           | IFF                                                          |
| .IMG           | GEM Bit Image (including XIMG)                               |
| .MAC/.MPT      | MacPaint                                                     |
| .NEO           | Neochrome                                                    |
| .PC1/.PC2/PC3  | Degas compressed images                                      |
| .PI1/.PI2/.PI3 | Degas uncompressed images                                    |
| .PI9           | Extended Degas (320*240 in 256 colors)                       |
| .Q16           | QOI-inspired Falcon True Color format (16-bit)               |
| .QOI           | Quite OK Image Format                                        |
| .RAG           | RAG-D!                                                       |
| .RAW           | Persistence of Vision (POV) Raytracer output.                |
| .TGA           | Targa (only uncompressed/RLE-compressed 16/25 bit RGB images) |
| .TRU           | IndyPaint (only pictures with "Indy"-header, no blocks)      |



## CREDITS

GIF-decoder by Sascha Springer, the rest by Tord Bärnfors with some recent help by Claude AI for version 1.2.



## LEGALITIES

Shower is released under Creative Commons CC0 1.0 Universal.



HISTORY
-------

###### Version 1.2 (2026):

* Added support for QOI and Q16 images.
* Several bugfixes.

###### Version 1.1 (1995):

* Bug that made Shower crash with pictures having a width between
         609 and 639 pixels fixed.
* Shower can now handle spaces before the picturename in the
         commandline (Devpac puts a space before the commandlinetext
         of some strange reason).
* Bug in GIF-display routines fixed. Mostly small GIF:s suffered
     from this bug, but they can now be displayed correctly.
* If a TRU-file doesn't have an "Indy"-header, shower no longer
         crashes, but quits nicely.
* Targa-support added.
* Double-VBL-Patch added. Now the display won't flicker on Falcons
         with this hardware-bug even if a lot of stuff is installed on
         the VBL.

###### Version 1.0:

* First released version



**Take care and have fun with your Falcon! :)**
