MSBT, short for **M**essage *S*tudio *B*inary *T*ext is a file format used to store messages linked to labels. PylibMS offers several function used for dealing with these files. Currently, the `LBL1`, `ATR1` and `TXT2`, and `TSY1` blocks are the main ones supported.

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
## Style Indexes
The index of styles in a MSBP object is located in the MSBTEntry object through the `.style_index` property, and the style object can be accessed through a MSBP object.
```py
index = entry.style_index
style = msbp.styles[index]
# >>> LMS.Project.Definitions.Style.LMS_Style object at 0x00
```