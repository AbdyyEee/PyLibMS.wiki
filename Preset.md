Presets are `Lua` filed used to decode tags. They define the structure and the functions to run when a specific tag is found, and can be user defined. 

# `Preset`
The preset class is used to handle preset files. To create a preset object, do the following:
```py
from LMS.Message.Preset import Preset

preset = Preset()
```
Accessing the presets `stream_functions` attribute allows you to access the functions associated with decoding tags. Wit a base Preset object, the `System` group of tags are already defined as per [this file.](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Message/System.lua). 

By default, PylibMS restricts the lua globals to [this list.](https://github.com/AbdyyEee/PylibMS/blob/main/LMS/Message/Preset_Constants.py#L1) for security. You may provide a list of strings when instantiating the object in order to alter this if needed.

## Generating preset files
To be able to read game defined tags, a preset needs to be generated for the game. A `MSBP` object will be needed to generate a preset.

```py
from LMS.Message.Preset import Preset

# Static method for generating a preset file
Preset.create_preset_file("Preset.lua", msbp)
```

## Preset file structure
The preset file includes functions for reading and writing each tag. Each tag has a wrapper function intended to return it's `read` and `write` methods. Nothing needs to be called as it is all done when reading and writing, however you likely will need to edit the function. Basic structure is as follows:
```lua
local function example()
    -- List items go here if a tag utilizes them
    local function read(data, reader)
    end 
    local function write(data, writer)
    end
end
```
```lua
local function mii_nickname()
    local type_items = {'Voice', 'Text'}
    local conversion_items = {'None', 'Kana'}

    local function read(data, reader)
	data['buffer'] = reader.read_uint8()
	data['type'] = type_items[reader.read_uint8({lua_index=true})]
	data['conversion'] = conversion_items[reader.read_uint8({lua_index=true})]
    end
    local function write(data, writer)
	writer.write_uint8(tonumber(data['buffer']))
	writer.write_uint8(index(type_items, data['type']))
	writer.write_uint8(index(conversion_items, data['conversion']))
    end 
    return {read, write}
end
```
Parameter names follow what is in brackets when reading, to set the value. In writing, the parameter name is used to index a dictionary of the values. **Editing parameter names will cause errors.**

## Using Presets to decode tags
```py
from LMS.Message.Preset import Preset

preset = Preset()
preset.load_preset_file("Preset.lua")

# Use it when reading a MSBT
msbt.read(reader_object, preset, msbp)

# Use it when writing a MSBT
msbt.write(writer_object, preset, msbp)
```

**A MSBT object always has to be provided if using a preset.** In case any erorr occurs, default tags are reverted to.

## The idea
The idea behind using functions to decode tags comes from the fact that Nintendo does not make their MSBP defined structure for each tag 1:1 with the game. Effectively, they use a similar system to where functions can define their own behavior when reading tags. By using this, in case any error occurs while reading a tag, they can be edited directly via the stream. In addition, user defined behavior can be used in cases where the tag needs special reading.



 