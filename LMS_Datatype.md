`LMS_Datatype` is an [enum](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Field/LMS_DataType.py) that represents the several data types for [tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) and [attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes).

## LMS Types
These types are the official LMS types used as their proper value definitions.
```py
UINT8 
UINT16
UINT32 
INT8
INT16 
INT32 
FLOAT32 
STRING 
LIST # Set values akin to an ENUM
```
## Interface Types
These types can be utilized over a real type to display a different value for a specific attribute. 
```py
BOOL = "bool"
BYTE = "byte"
```
Note: both types are read as single bytes from a stream, and only are able to be set from a [TitleConfig](https://github.com/AbdyyEee/PylibMS/wiki/TitleConfig).

