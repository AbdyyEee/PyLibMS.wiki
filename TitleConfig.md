TitleConfigs are configuration file used to alter how attributes, tags, and nodes are read. They come in the form of `yaml` files.

# Properties
### ```attribute_configs``` 
Dictionary of all the attribute configs mapped to their name.
### ```tag_config``` 
The tag config object for the title.
## Loading
TitleConfigs can be loaded in several ways, each of them return a `TitleConfig` object.
```py
# From a preset
config = TitleConfig.load_preset("Tomodachi Life")
```
Full list of valid [Presets](https://github.com/AbdyyEee/PylibMS/tree/main/LMS/TitleConfig/Presets).
```py
# From file path
config = TitleConfig.load_file("Configs/Title.yaml")
```
For custom loading, the content can be directly specified using a string or dictionary.
```py
content: str | dict
config = TitleConfig.load_config(content)
```
## Generating
Configs can be created by utilizing a MSBP object.
```py
from LMS.Project.MSBPRead import read_msbp
from LMS.TitleConfig.Config import TitleConfig

with open(path, "rb") as f:
    msbp = read_msbp(f)

TitleConfig.generate_file("Config.yaml", msbp)
```
## Attribute Configs
Attribute configs describe the structure of each attribute entry so that they are able to be fully decoded. There may be multiple for one game. Here is an example format for a singular entry.

```yaml
name: Main
description: The main attribute entries.
definitions:
  - name: Definition1
    description: 'The first definition.'
    datatype: uint8
  - name: Definition2
    description: 'The second definition.'
    datatype: uint16
```
The attribute is accessed by the name, and can be passed into `read_msbt` when reading.
```py
from LMS.Message.MSBTStream import read_msbt
from LMS.TitleConfig.Config import TitleConfig

game_config = TitleConfig.load_file("Game.yaml")
main_config = game_config.attribute_configs["Main"]

with open(path, "rb") as f:
    msbp = read_msbt(f, attribute_config=main_config)

```



