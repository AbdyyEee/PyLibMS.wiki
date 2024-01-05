`LMS_BinaryTypes` is an enum that represents the several data types for [tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) and [attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes).

**Note** This list has not been figured out completely and will be updated as time goes. View the full enum [here](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Common/LMS_Enum.py)

### 8-bit types
```py
 UINT8_0 = 0
 UINT8_1 = 3
 FLOAT = 6
```
A float type has not been confirmed to be found in an official MSBT yet.
### 16-bit types
```py
UINT16_0 = 1
UINT16_1 = 4
UINT16_2 = 7
```
### 32-bit types
```py
UINT32_0 = 2
UINT32_1 = 5
```
### String type
String types are `UInt32` values that is an offset to the string table in `ATR1`. Each offset will be valid and point to a string even if empty.
```py
STRING = 8
```
### List Index
List index type is equivalent to an enum with each value of the list representing constant names.
```py
LIST_INDEX = 9
```