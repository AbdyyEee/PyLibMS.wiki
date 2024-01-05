MSBT, short for **M**essage *S*tudio *B*inary *T*ext is a file format used to store messages linked to labels. PylibMS offers several function used for dealing with these files. Currently, the `LBL1`, `ATR1` and `TXT2` blocks are the main ones supported.

### Reading 
```py
from LMS.Message.MSBT import MSBT
from LMS.Stream.Reader import Reader

# Create the MSBT object
msbt = MSBT()

with open("Ballad.msbt", "rb+") as message:
    # Create the reader object 
    reader = Reader(message.read())
    # Read the MSBT
    msbt.read(reader)
```
Now, you can access several attributes of the MSBT object through, `msbt.LBL1.labels`, `msbt.ATR1.attributes`, and `msbt.TXT2.messages`.

### Writing 
```py
from LMS.Stream.Writer import Writer

with open("Output.msbt", "rb+) as message:
    # Create the writer object with a byte stream
    data = b""
    # Create the writer
    writer = Writer(data) 
    # Write the MSBT
    msbt.write(writer)
    # Write to the file 
    message.write(data)
```
As an alternative, you can do the following if a variable is uneeded.
```py
with open("Output.msbt", "rb+) as message:
    # Create the writer object with a byte stream
    writer = Writer(b"")
    # Write the MSBT
    msbt.write(writer)
    # Write to the file 
    message.write(writer.get_data())
```
### Control Tags
See [Control Tags](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags)

### Attributes
See [Attributes](https://github.com/AbdyyEee/PylibMS/wiki/Attributes)


