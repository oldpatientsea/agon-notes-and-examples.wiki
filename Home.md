Scratch pad for fleshing out topics before moving to markdown files.

"I've been thinking that it would be advantageous to get a structured environment for application development, especially gaming, both from a team, as well as tools, perspective. While a non-gamer myself, it is important to acknowledge that the vast majority of these systems will end up playing games and the quicker, and better, support there is, the more exponential the uptake will be." (JVZ, Facebook)

## Developing on the AgonLight and AgonLight2 Itself

### BASIC

Inline Chapters 1-4 of Z80 basic
Add sections for things that are not implemented in source but have been added by Dean.

### BASIC with Inline Assembler

The old school way. Add quick overview and example.

### Forth

Add links.

## Developing for the AgonLight and AgonLight2 on a Second Computer

### Tools

#### All Platforms

##### ESP32
Arduino
Visual Studio Code (Is this possible? If so how?)
Other?

##### eZ80
ZDS 


#### Windows Specific

#### Mac Specific

#### Linux Specific
ZDS works on Wine (tested with Debian stable)
USB debug cable does not work but ethernet one does.


### Libraries

I'm using the Zilog Developer Studio (ZDS) on a Win10 currently. That's were the defines.h is included from, some small macros and typedefs, I'll send it to you separately

    And you can download the Agon-master project as a whole.

    Like



Updated my MOS interface library, which now provides all MOS 1.03 API calls as a C function. It also provides C access to the various MOS sysvar variables. The VDP interface library has also been updated for VDP 1.03

https://github.com/envenomator/Agon/tree/master/Libraries 







## Building Bins

### Requirements

    [ZDS II tools](https://zilog.com/index.php?option=com_zcm&task=view&soft_id=38&Itemid=74)

This runs under Wine.    

A hex to binary convertor, for example [hex2bin](https://hex2bin.sourceforge.net/)

To compile hex2bin on latest Debian using latest gcc need to edit makefile and pass `-fcommon` as compiler flag, ie edit line to read.

`CPFLAGS = -std=c99 -O2 -Wall -pedantic -fcommon`

Instructions

    Clone the repository

    For BBC BASIC Copy the latest [mos_api.inc](https://github.com/breakintoprogram/agon-mos/blob/main/src/mos_api.inc) from the MOS repository to the local BBC BASIC folder
    Open .zdsproj file in ZDS Studio
    Click 'Rebuild All' from the build menu
    This creates a NAME.hex file in the Debug directory
    Use hex2bin to convert the hex file to a bin file
    Rename the bin file NAME.bin

 linux cmd to convert the .hex file to binary: 'objcopy -I ihex BBC\ Basic.hex -O binary bbcbasic.bin'.
 
  objcopy executable itself is from the binutils package
  
  
  For those who are assembling bbcbasic.bin from source; clone the BBC Basic and MOS repositories locally. Then copy the latest 'mos_api.inc' over from the MOS repository to the BBC Basic repo, open the 'BBC Basic.zdsproj' project file in ZDS studio and hit 'Rebuild all' from the 'Build' menu.
Then from the resulting Debug directory, I issue this linux cmd to convert the .hex file to binary: 'objcopy -I ihex BBC\ Basic.hex -O binary bbcbasic.bin'.
The result can be copied to the SD card and LOADed from the MOS command line.
The objcopy executable itself is from the binutils package, that you might need to install beforehand, depending on your distro.


Next need CRC if going to use flash tool

TODO add details of flash tool
https://github.com/envenomator/agon-flash
TODO add CRC instructions
TODO tidy formatting, flesh out instructions
TODO add table of versions, compatability, CRCs

TODO ADD DETAILS OF TOOL TO SEND FILES VIA SERIAL


Flashing

*cables
* pin headers
https://github.com/S0urceror/AgonElectronHAL
https://github.com/S0urceror/AgonElectronFlash?fbclid=IwAR3k3OkEDFjt452q1rlz0aMOxdf0snN4l1wtrq-GUBXc_B0fPVtxWRBH6Oc
https://github.com/S0urceror/agon-zdi-load?fbclid=IwAR3IJbxKdWkzzAHVvFGhlZJH-eq7kc38eWb5LPdtlShOcV6ndcJeMhDK5FA
* flashtool


I just want a solution to push C compiled .bin files from my PC to test on the Agon. A remote debugger eventually might be nice.
There are two solutions that currently help you do this, both sending Intel Hex codes over serial to the ez80 memory for direct execution; mine (agon-hexload utility) or the solution from S0urceror (AgonElectroHAL). You'd need to bin2hex your program to Intel hex format and blast it over the serial, or if you are using a compiler/assembler that outputs Intel hex codes (like the one from Zilog) than the bin2hex step can be skipped.

You can indeed use the GPIO serial with an FTDI convertor. If you're willing to patch the VDP (using my patch-script in the repo), you can use the serial interface over the USB-C without any FTDI convertor. I use this all the time to send my assembly / C code to Agon, saves me a lot of time.

If you bin2hex your sprites/bitmaps (or use objcopy), there will be no load address set to the Intel hex file. agon-hexload will then just transfer all data to 0x40000 by default. If you give it a filename as option, it will dump it to the file immediately after reception. That's how I transfer my content to the SD card without swaps, regardless of the type of content





https://github.com/envenomator/Agon/tree/master/Libraries
https://github.com/schur/Agon-Light-Assembly
https://github.com/james7780/AgonLightEmuSDL
https://github.com/avalonbits/agon/tree/main/asm

Keyboard -

https://github.com/No0ne/ps2x2pico