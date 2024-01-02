PylibMS offers additional control tag manipulation and viewing options.

## Decoding

Using PylibMS, Control tags can be completely decoded. As an example:
- Encoded (Kuriimu): `<n0.3:00-00-00-FF>`
- Decoded (PylibMS): `<System::Color r="0" g="0" b="0" a="255">`

PylibMS uses syntax directly from the offical libMessageStudio tool. To decode tags provide a valid msbp object when reading.
```py
from LMS.Message.MSBT import MSBT
from LMS.Project.MSBP import MSBP

with open("Project.msbp", "rb") as project:
    msbp = MSBP()
    reader = Reader(message.read())
  
with open("Message.msbt", "rb") as message:
    msbt = MSBT()
    reader = Reader(message.read())
    msbt.read(reader, msbp)
```
Encoded syntax can be fallen back to if a MSBP object is not provided but all tags from the system group, being `Ruby`, `Font`, `Size`, `Color` and `PageBreak` will automatically be decoded with or without a MSBP object.

## Tag Utility
Tag Utility is a static class that houses many tag related functions. 

### `get_group_and_tag_names(tag: str) -> tuple[str, str]`
#### Returns a list of the group and tag name given a tag.
```py
Tag_Utility.get_group_and_tag_names("<System::PageBreak>") # Returns (System, PageBreak)
```
### `has_parameters(tag: str) -> bool`
#### Returns if a tag has parameter or not.
```py
Tag_Utility.has_parameters("<System::PageBreak>") # Returns False
Tag_Utility.get_group_and_tag_names('<System::Size percent="2">') # Returns True
```
### `is_tag(message: str) -> bool:`
#### Returns if the message is a tag. Note: All the function does is check if the message starts with `<` and ends with `>`, therefore those characters can't exist in the regular message.
### `split_message_by_tag(message: str) -> list[str]:`
#### Splits a message by the control tags.
```py
Tag_Utility.split_message_by_tag("Hello!<System::PageBreak>How are you?") 
# ["Hello!", "<System::PageBreak>", "How are you?"]
```
### `tag_encoded(tag: str) -> bool:`
#### Returns if a tag is encoded or not.
```py
Tag_Utility.tag_encoded("<System::PageBreak>") # Returns False
Tag_Utility.tag_encoded("<n0.4:>") # Returns True
```
### `read_encoded_tag(reader: Reader) -> str:`
#### Reads an encoded tag from a stream. Used by `MSBT.read`
### `read_decoded_tag(reader: Reader, msbp: MSBP) -> str:`
#### Reads a decoded tag from a stream. Used by `MSBT.read`
### `write_encoded_tag(writer: Writer, tag: str) -> None:`
#### Reads an encoded tag from a stream. Used by `MSBT.write`
### `write_decoded_tag(writer: Writer, tag: str, msbp: MSBP) -> None:`
#### Writes a decoded control tag to a stream.
### `get_decoded_tag_information(tag: str) -> dict:`
#### Returns all the information of a decoded tag.
```py
Tag_Utility.get_decoded_tag_information('<System::Color r="0" g="0 b="0" a="255>')
# {"group_name": "System", "tag_name": "Color", "parameters": {"r": "0", "g": "0", "b": "0", "a": "255"}}
```
### `get_str_parameter_representation(parameters: dict[str, str): -> str`
#### Returns the parameters in a dictionary as the formatted part of a tag.
Tag_Utility.get_str_parameter_representation({"r": "0", "g": "0", "b": "0", "a": "255"})
# "r="0" g="0" b="0" a="255"
### `get_dict_parameter_representation(tag: str): -> dict[str, str]`
#### Returns the parameters of the ag in a dictionary.