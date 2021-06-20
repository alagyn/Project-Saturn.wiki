This section covers functions related to checking datatypes on the Lua Stack.

See the [LuaTypes documentation](https://github.com/alagyn/Project-Saturn/wiki/Lua)

These functions are synonymous with ``` lua_is***(L, index) ```

See the [https://www.lua.org/manual/5.4/manual.html#lua_isboolean official Lua documentation] for more info.
___


```C++
bool is<LuaType t>(int idx)
```

Args:
- LuaType t: The type to check
- int idx: the stack index to check

Return: true if the item at the index is the requested type.

___

```C++
bool is_noneOrNil(int idx)
```
Args:
- int idx: the stack index to check

Return: true if the item at the index is of type None or the index is invalid (i.e., has no type)
