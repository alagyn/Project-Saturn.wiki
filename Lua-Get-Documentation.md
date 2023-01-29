This section covers functions related to getting values from tables.

#### Contents  
[get_global](#get_global)  
[get](#get)  
[get index](#get-index)  
[get key](#get-key)  
[get_raw](#get-raw)  
[get_raw index](#get-raw-index)  
[get_raw key](#get-raw-key)  
[get_raw pointer](#get-raw-pointer)  
[get_metatable](#get_metatable)  
[get_iUserVal](#get_iUserVal)  

----  
#### get_global  
```C++
LuaType get_global(const std::string& name);
```
Pushes the global variable with the specified name onto the stack  
[[lua_getglobal|https://www.lua.org/manual/5.4/manual.html#lua_getglobal]]

Args:
- string name: The global variables name

Return: The datatype of the variable retrieved

----  
#### get  

```C++
LuaType get(int tableIdx);
```
Pops one value off the stack and uses it as a key into the table
at the specified index, placing the result onto the stack
(pushes ```t[key]```). This may trigger an "index" metamethod.  
[[lua_gettable|https://www.lua.org/manual/5.4/manual.html#lua_gettable]]

Args:
- int tableIdx: The index of the table

Stack:
- (-1): Key

Return: The datatype of the variable retrieved

----
#### get index
```C++
LuaType get(int tableIdx, LuaInt idx);
```
Pushes the item at the specified index in the specified table onto the stack
(pushes ```t[idx]```). This may trigger an "index" metamethod.  
[[lua_geti|https://www.lua.org/manual/5.4/manual.html#lua_geti]]

Args:
- int tableIdx: The index of the table
- LuaInt idx: The index of the requested item in the table

Return: The datatype of the variable retrieved

----
#### get key
```C++
LuaType get(int tableIdx, const std::string& key);
```
Pushes the item with the specified key in the specified table onto the stack
(pushes ```t[key]```). This may trigger an "index" metamethod.  
[[lua_getfield|https://www.lua.org/manual/5.4/manual.html#lua_getfield]]

Args:
- int tableIdx: The index of the table
- string key: The key of the requested item in the table

Return: The datatype of the variable retrieved.

----
#### get_raw
```C++
LuaType get_raw(int tableIdx);
```
Pops one value off the stack and uses it as a key into the table
at the specified index, placing the result onto the stack
(pushes ```t[key]```). Similar to ```get(tableIdx)```, but does **not**
trigger metamethods.  
[[lua_rawget|https://www.lua.org/manual/5.4/manual.html#lua_rawget]]

Args:
- int tableIdx: The index of the table

Stack:
- (-1): Key

Return: The datatype of the variable retrieved.

----
#### get_raw index
```C++
LuaType get_raw(int tableIdx, LuaInt idx);
```
Pushes the item at the specified index in the specified table onto the stack
(pushes ```t[idx]```). Similar to ```get(tableIdx, idx)```, but does **not**
trigger metamethods.  
[[lua_rawgeti|https://www.lua.org/manual/5.4/manual.html#lua_rawgeti]]

Args:
- int tableIdx: The index of the table
- LuaInt idx: The index of the requested item in the table

Return: The datatype of the variable retrieved

----
#### get_raw pointer
```C++
LuaType get_raw(int tableIdx, const void* p);
```
Retrieves and pushes an item from the specified table using the passed pointer
as an index (pushes ```t[p]```). Does **not** trigger metamethods.  
[[lua_rawgetp|https://www.lua.org/manual/5.4/manual.html#lua_rawgetp]]

Args:
- int tableIdx: The index of the table
- void\* p: Pointer to use as an index

Return: The datatype of the variable retrieved

----
#### get_metatable
```C++
bool get_metatable(int tableIdx);
```
If the table at the passed index has a metatable, it is pushed onto the stack
and function returns True. Else, nothing is pushed and False is returned.  
[[lua_getmetatable|https://www.lua.org/manual/5.4/manual.html#lua_getmetatable]]

Args:
- int tableIdx: the index of the table

Return: True if table contained a metatable.

----
#### get_iUserVal
```C++
LuaType get_iUserVal(int udIdx, int n = 0);
```
Pushes the n-th user values in the full userdata at the specified index.
If the userdata does not contain the given index, a Nil is pushed and
```LuaType::None``` is returned.  
[[lua_getiuservalue|https://www.lua.org/manual/5.4/manual.html#lua_getiuservalue]]

Args:
- int udIdx: The index of the full userdata
- int n: The index within the userdata to retrieve

Return: The datatype of the variable retrieved

----
