`LMS_Datatype` is an [enum](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Field/LMS_DataType.py) that represents the several data types for [tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) and [attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes).

## LMS Types
These types are the official LMS types used as their proper value definitions.
```py
UINT8 # 1 byte
UINT16 # 2 bytes
UINT32 # 4 bytes
INT8 # 1 byte
INT16 # 2 bytes
INT32 # 4 bytes
FLOAT32 # 4 bytes
STRING 
LIST # 1 byte
```
## Interface Types
These types can be utilized over a real type to display a different value for a specific attribute. 
```py
BOOL = "bool" # 1 byte
BYTE = "byte" # 1 byte
```
Note: Both types are only able to be set from a [TitleConfig](https://github.com/AbdyyEee/PylibMS/wiki/TitleConfig).

