TitleConfigs are configuration file used to alter how attributes, tags, and nodes are read. They come in the form of `yaml` files.

# Properties
### ```attribute_configs``` - Dictionary of all the attribute configs mapped to their name.
### ```tag_config``` - The tag config object for the title.
# Loading
TitleConfigs can be loaded in several ways.
```py
# From file path
TitleConfig.load_file("Configs/Title.yaml")
```
For custom loading, the content can be directly specified using a string or dictionary.
```py
TitleConfig.load_config(content)
```

