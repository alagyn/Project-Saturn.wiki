This section covers functions related to checking datatypes on the Lua Stack.
See the [[LuaTypes documentation|Lua Types]] for more info on types.

These functions are synonymous with `lua_is***(L, index)`
See the [[official Lua documentation|https://www.lua.org/manual/5.4/manual.html#lua_isboolean]] for more info.

----


```C++
bool is<LuaType t>(int idx)
```
Template Args:
- LuaType t: The type to check for

Args:
- int idx: The stack index to check

Return:
- True if the item at the requested index is the requested type
----

```C++
bool is_noneOrNil(int idx)
```
Args:
- int idx: the stack index to check

Return: 
- True if the item at the index is of type None or the index is invalid (i.e., has no type)

```C++
bool is_yieldable(LuaThread t)
```
Args:
- LuaThread t: the thread to check

Return: 
- True if the passed thread/coroutine is yieldable
