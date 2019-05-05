# Defining and Using Mixins

## Defining Mixins

Mixins are packaged methods implemented inside scripts for reuse instead of in objects. Declare them the same way as methods in objects, but use the keyword `Mixin` and `EndMixin` instead of `Class` and `EndClass`.

```
Mixin

Function "serialize" Begin
  var map = ds_map_create(),
      properties = variable_instance_get_names(id);
	map[? "x"] = x;
	map[? "y"] = y;
	map[? "object_index"] = object_get_name(object_index);
  for (var i = array_length_1d(properties)-1; i >= 0; i--) {
    var prop = properties[i];
    map[? prop] = variable_instance_get(id, prop);
  }
  Return map AndOut;
End

EndMixin
```

## Using Mixins

Mixins can be copied into objects or other mixins using the `Mix` keyword. This must come *immediately before* the `EndClass` or `EndMethod` keyword. If specified, you must provide a mixin script or an array of mixin scripts.

```
Class
  
  Function "say" Begin
    show_message(Arg[0]);
  End

  Mix mixin_serializable;

EndClass
```
```
var data = ds_map_create(),
    list = ds_list_create(),
    list_size = 0;
ds_map_add_list(data, "insts", list);
with (obj_serializable_example) {
  ds_list_add(list, o(self, "serialize"));
  ds_list_mark_as_map(list, list_size++);
}
var f = file_text_open_write(working_directory + "save.json");
file_text_write_string(f, json_encode(data));
file_text_close(f);
ds_map_destroy(data);
```