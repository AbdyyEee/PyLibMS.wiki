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
    reader = Reader(project.read())
    msbp.read(reader)
  
with open("Message.msbt", "rb") as message:
    msbt = MSBT()
    reader = Reader(message.read())
    msbt.read(reader, msbp)
```
Encoded syntax can be fallen back to if a MSBP object is not provided but all tags from the system group, being `Ruby`, `Font`, `Size`, `Color` and `PageBreak` will automatically be decoded with or without a MSBP object.

## Tag Utility
Tag Utility is a static class that houses many tag related functions. 

### `get_group_and_tag_names`
Returns a list of the group and tag name given a tag.
```py
Tag_Utility.get_group_and_tag_names("<System::PageBreak>") #
# Returns (System, PageBreak)
```
### `has_parameters`
Returns if a tag has parameter or not.
```py
Tag_Utility.has_parameters("<System::PageBreak>") # Returns False
Tag_Utility.get_group_and_tag_names('<System::Size percent="2">') # Returns True
```
### `is_tag`
Returns if the message is a tag. Note: All the function does is check if the message starts with `<` and ends with `>`, therefore those characters can't exist in the regular message.
### `split_message_by_tag`
Splits a message by the control tags.
```py
Tag_Utility.split_message_by_tag("Hello!<System::PageBreak>How are you?") 
# Returns ["Hello!", "<System::PageBreak>", "How are you?"]
```
### `tag_encoded`
Returns if a tag is encoded or not.
```py
Tag_Utility.tag_encoded("<System::PageBreak>") # Returns False
Tag_Utility.tag_encoded("<n0.4:>") # Returns True
```
### `read_encoded_tag`
Reads an encoded tag from a stream. Used by `MSBT.read`
### `read_decoded_tag`
Reads a decoded tag from a stream. Used by `MSBT.read`
### `write_encoded_tag`
Reads an encoded tag from a stream. Used by `MSBT.write`
### `write_decoded_tag`
#### Writes a decoded control tag to a stream. Used by `MSBT.write`
### `get_decoded_tag_information`
#### Returns all the information of a decoded tag.
```py
Tag_Utility.get_decoded_tag_information('<System::Color r="0" g="0 b="0" a="255>')
# Returns {"group_name": "System", "tag_name": "Color", "parameters": {"r": "0", "g": "0", "b": "0", "a": "255"}}
```
### `get_str_parameter_representation`
#### Returns the parameters in a dictionary as the formatted part of a tag.
```py
Tag_Utility.get_str_parameter_representation({"r": "0", "g": "0", "b": "0", "a": "255"})
# Returns '"r="0" g="0" b="0" a="255"'
```
### `get_dict_parameter_representation`
Returns the parameters of the tag in a dictionary.
```py
Tag_Utility.get_dict_parameter_representation('<System::Color r="0" g="0 b="0" a="255>')
# Returns {"r": "0", "g": "0", "b": "0", "a": "255"}
```