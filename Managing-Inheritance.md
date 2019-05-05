# Managing Inheritance

## Overview

If a method is not found in an object, the `EndClass` keyword will automatically search any applicable mixins, followed by the parent for an appropriate implementation. This allows the standard parent mechanism to be used the same way inheritance is used in ordinary OOP.

## Overriding Methods and Calling Pre-Override Methods

Defining a method of the same name as one in a mixin or the parent automatically overrides it. If you wish to call the pre-override version, you may use `o(...)` with the method specified as `["method" FromMixin mixin]` or `["method" FromClass object]`.

### Example

`obj_animal`
```
Class

Function "say" Begin
  show_message(Arg[0]);
End

EndClass
```

`obj_fish` (child of `obj_animal`)
```
Class

Function "say" Begin
  show_message("BLUB!");
End

EndClass
```

`obj_parrot` (child of `obj_animal`)
```
Class

Function "say" Begin
  o(self, ["say" FromClass obj_animal], "SQUAK! " + Arg[0]);
End

EndClass
```

Example code
```
o(my_fish, "say", "something"); // shows "BLUB!"
o(my_parrot, "say", "Polly wants a cracker!"); // shows "SQUAK! Polly wants a cracker!"
```