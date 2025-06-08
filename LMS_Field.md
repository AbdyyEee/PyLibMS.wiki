A LMS_Field is a value mapped to its definition set from a config, used in [Attribute](https://github.com/AbdyyEee/PylibMS/wiki/Attributes) values and [Tag](https://github.com/AbdyyEee/PylibMS/wiki/Control-Tags) parameters. Values are validated at instantiation and when set programmatically. 

## Properties
### `name`: Field name
### `description`: Field description
### `value`: Stored value (int, str, float, bytes, bool)
### `datatype`: The data type enum of the value
### `list_items`: Valid options for `LIST` fields
