PylibMS is a library for the Nintendo LMS (libMessageStudio) file formats on Nintendo 3DS and Wii U.

## What's supported?
### MSBT
- Full reading and writing of the `LBL1`, `ATR1`, and `TXT2` blocks in little or big endian.
- Complete tag decoding for system group and MSBP defined groups.
- Several functions for dealing with control tags and its properties
- Complete attrbute decoding for the `ATR1` block using a MSBP.
### MSBP
- Complete reading of every block in little or big endian.
- Retrieving the structure of tags and attributes.

## What's planned?
### MSBT
- TSY1 block support.
### MSBP
- Complete writing.
### MSBF
- Implement the entire format from FLW3 editor with more functionality.
