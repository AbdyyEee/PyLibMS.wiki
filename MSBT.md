MSBT, short for **M**essage *S*tudio *B*inary *T*ext is a file format used to store messages linked to labels. PylibMS offers several functions used for dealing with these files. 

### Reading 
```py
from LMS.Message.MSBTStream import read_msbt

# Create the MSBT object
with open("Drama.msbt", "rb+") as f:
    msbt = read_msbt(f)
```

### Writing 
```py
from LMS.Message.MSBTStream import write_msbt

with open("Out.msbt", "wb") as f:
    write_msbt(f, msbt)
```

## MSBTEntry
Accessing relevant data is done through the [MSBTEntry](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Message/MSBTEntry.py) class. 

```py
# By index
entry = msbt.entries[4]
entry.name 
# >>> Entry04
```
```py
# By name
entry = msbt.get_entry("Entry04")
```
## Messages
Text is accessed through a `LMS_MessageText` object. This class gives extra tag manipulation functionality.
```py
message = entry.message
message.text
# >>> "Hi"
```
Additonally, the list of control tags can be retrieved from the current message.
```py
message.tags
# >>> [<LMS.Message.Tag.LMS_Tag.LMS_EncodedTag object at 0x00>, <LMS.Message.Tag.LMS_Tag.LMS_DecodedTag object at 0x1>]
```
For more info on tags, see [Control Tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags).
## Attributes
Attributes are containers of [fields](https://github.com/AbdyyEee/PylibMS/wiki/LMS_Field) mapped to each label in a MSBT file. These may be byte objects when encoded, and LMS_Fields when decoded, depending on if a [TitleConfig](https://github.com/AbdyyEee/PylibMS/wiki/TitleConfig) is provided.

```py
# Encoded attributes (by default)
msbt = read_msbt(f)
entry = msbt.get_entry("Entry00")
entry.attribute
# >>> b"\x01\x01\x00\x00"
```
```py
# Decoded attributes
msbt = read_msbt(f, attribute_config["Main"])
entry = msbt.get_entry("Entry00")
entry.attribute
```
```py
# >>> {"RegionJP": LMS_Field(value="Enabled"), "RegionEU": LMS_Field(value="Enabled"), "RegionEU": LMS_Field(value="Disabled"), "RegionKR": LMS_Field(value="Disabled"))
```
## Style Indexes
The index of styles in a MSBP object is located in the MSBTEntry object through the `.style_index` property, and the style object can be accessed through a MSBP object.
```py
index = entry.style_index
style = msbp.styles[index]
# >>> LMS.Project.Definitions.Style.LMS_Style object at 0x00
```