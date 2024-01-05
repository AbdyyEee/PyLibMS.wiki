Attributes in essence are variables and data stored like a configuration file within a MSBT. Usually you would not be able to view this data, but with PylibMS it is possible to view and achieve complete decoding. Provide an MSBP with reading and attributes will be decoded.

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

As an example, an attribute entry in a MSBT file about food could be the following.
```py
{
 "Price": 200,
 "Quantity": 50,
 "Plural": "Apples"
}
``` 
**Note**: attributes will not be decoded if the following occurs:
* The bytes per attribute does not align with the MSBP structure. This is typically done in games that define a singular MSBP but vary the attributes defined per each MSBT. 
   * You can access the bytes per attribute by doing `len(MSBT.ATR1.attributes[0])`.
* If any error occurs during reading.

If any of the above occurs attributes will be reverted to byte objects.

### Attribute Structure
An attribute entry follows the structure `label:value`. To view how attributes are defined, use the `MSBP.get_attribute_structure` method.

## Methods
### `MSBT.ATR1.create_decoded_attribute` 
Adds an attribute, setting each value to the default for each type. The default values are the following.
* `UInt8`, `UInt16`, `UInt32`, - 0
* `String` - ""
* `List`  - Index 0 of list
### `MSBT.ATR1.attributes_valid`
Checks if the attributes are decoded and valid, as in they are not type bytes or are empty. Returns True if the length of the attributes are greater than 0 and are decoded.
### `MSBP.get_attribute_structure`
Returns a formatted dictionary of all the data in the ATI2, ALB1, ALI2 blocks.