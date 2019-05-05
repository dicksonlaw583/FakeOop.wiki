# Defining and Calling Methods

## Defining Methods

Methods are defined in an object's OOP event, which is User Event 15 by default. If you already use User Event 15 for other purposes, you can change this in the macro `__FAKEOOP_EVENT__`.

In the OOP event, start with the keyword `Class`, then add methods in the form `Function "methodName" Begin ... End`, then end with the keyword `EndClass`.

Methods can access arguments using `Arg[n]` (similar to the standard `argument[n]` syntax) and the number of arguments using `Args` (similar to `argument_count`). They can also "return" values using `Return ... AndOut;`, similar to the standard `return` syntax.

```
Class

Function "say" Begin
  show_message(Arg[0]);
End

Function "getInRoomId" Begin
  Return room_get_name(room) + "," + string(xstart) + "," + string(ystart) AndOut;
End

EndClass
```

## Calling Methods

`o(subject, method, ...)` or `o([subject, method, ...])` calls a "method" in the given subject.

- `subject` can be anything that a `with` block can apply to (i.e. instance ID, object ID, `self`, `other`, `all`).
- `method` can be a single string to specify a method, or `["method" FromMixin mixin]` or `["method" FromClass obj]` to force a call to that method in a specific implementation.
- `...` can be any number of parameters (including blank).

```
o(self, "say", "Hello world!");
o(instance_place(x, y, obj_something), ["say" FromMixin talking], "How are you, world?");
o([self, "say", "Hello again, world!"]);
```