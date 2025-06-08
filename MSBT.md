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
# By name
entry = msbt.get_entry("Entry04")
```

