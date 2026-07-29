`LMS_Datatype` is an [enum](https://github.com/AbdyyEee/PylibMS/blob/main/lms/common/lms_datatype.py) that represents the several data types for [tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) and [attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes).

## LMS Types
These types are the official LMS types used as their proper value definitions.

| Name      | Alias                          | Size |
|-----------|--------------------------------|------|
| UINT8     | `u8`                           | 1    |
| INT8      | `i8`                           | 1    |
| LIST/ENUM | `list` (functionally = `enum`) | 1    |
| UINT16    | `u16`                          | 2    |
| INT16     | `i16`                          | 2    |
| UINT32    | `u32`                          | 4    |
| INT32     | `i32`                          | 4    |
| STRING    | `str`                          | 4    |

## Interface Types
These types can be utilized over a real type to display a different value for a specific attribute. 
| Name    | Alias  |
|---------|--------|
| BOOLEAN | `bool` |
| BYTE    | `byte` |

Note: Both types are only able to be set from a [TitleConfig](https://github.com/AbdyyEee/PylibMS/wiki/TitleConfig).

