Text is accessed through a `LMS_MessageText` object from a MSBTEntry. This class gives extra tag manipulation functionality.
```py
message = entry.message
message.text
# >>> "Hi"
```
Additonally, the list of control tags can be retrieved from the current message.
```py
message.tags
# >>> [<LMS.Message.Tag.LMS_Tag.LMS_EncodedTag object at 0x00>, <LMS.Message.Tag.LMS_Tag.LMS_DecodedTag object at 0x1

## Tag Formats
Tags parsed from PylibMS may be encoded or decoded. The type of tag is determined by it's parameters.

- Encoded: `[1:3 00-00-00-CD]`
- Encoded: `[Mii:Nickname 01-00-00-CD]`
- Decoded: `[System:Color r="0" g="0" b="0" a="255"]`
- Decoded: `[Reference:SpecialProduct buffer="0" type="Name" sp="Plural"]`

The value preceding the colon is always the tag group, and value after is the index of the tag in that group. When a config is provided, they are replaced by their names. Tag groups are a container that group related tags together.

## Tag Properties
Both types of tags are stored as `LMS_EncodedTag` and `LMS_DecodedTag` [objects](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Message/Tag/LMS_Tag.py), they each share the following properties:
### `group_index` - the index of the group for the game
### `tag_index` - the index of the tag in the group.
### `parameters` - the parameters for the tag. May be a list of hex strings or a [Field map](https://github.com/AbdyyEee/PylibMS/wiki/LMS_Field).
### `group_name` - the name of the group for the game. This is optional.
### `tag_name` - the name of the tag in the group. This is optional.

