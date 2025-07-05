`LMS_Datatype` is an [enum](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Field/LMS_DataType.py) that represents the several data types for [tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) and [attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes).

## LMS Types
These types are the official LMS types used as their proper value definitions.

### Single Byte Types
* `UINT8` 
* `INT8`
* `LIST` (1 byte index in list items)
### Two Byte Types
* `UINT16`
* `INT16`
### 4 Byte Types
* `INT32`
* `FLOAT32`
* `STRING` (4 byte offset to string)

## Interface Types
These types can be utilized over a real type to display a different value for a specific attribute. 
* `BOOL` 
* `BYTE`

Note: Both types are only able to be set from a [TitleConfig](https://github.com/AbdyyEee/PylibMS/wiki/TitleConfig).

