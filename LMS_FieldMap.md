`LMS_FieldMap` is a class that wraps a basic dictionary in python. Intended for more controlled access for Tag and Attribute values. It stores field names mapped to their [LMS_Field](./LMS_Field) objects. There must be a tag config or attribute config used when reading the `msbt` in order to create a field map.

# Methods
* `get_field`: Retrieves the field under a specific names.
* `set_value`: Sets the value of a specific field. Must follow the specifications of the type.
* `to_dict`: Converts the field map to a regular dictionary of values.
