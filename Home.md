Scratch pad for fleshing out topics before moving to markdown files.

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

Next need CRC if going to use flash tool

TODO add details of flash tool
https://github.com/envenomator/agon-flash
TODO add CRC instructions
TODO tidy formatting, flesh out instructions
TODO add table of versions, compatability, CRCs