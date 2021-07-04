This section covers functions related to updating values in tables.

#### Contents  
[set_global](#set_global)  
[set ](#set)  
[set index](#set-index)  
[set key](#set-key)  
[set_raw](#set-raw)  
[set_raw index](#set-raw-index)  
[set_raw pointer](#set-raw-pointer)  
[set_metatable](#set_metatable)  
[set_iUserVal](#set_iUserVal)  

----
#### set_global
```C++
void set_global(const std::string& name)
```
Pops a value off the stack and sets it to the value of the requested global variable.  
[[lua_setglobal|https://www.lua.org/manual/5.4/manual.html#lua_setglobal]]

Args:
- string name: The global variable's name

Stack:
- (-1): Value

----
#### set

```C++
void set(int tableIdx)
```
Pops two items off the stack and places the entry into the requested table.  
Essentially ```t[key] = value```. May trigger a "newindex" metamethod.  
[[lua_settable|https://www.lua.org/manual/5.4/manual.html#lua_settable]]

Args:
- int tableIdx: The index of the table

Stack:
- (-1): Value
- (-2): Key

----
#### set index
```C++
void set(int tableIdx, LuaInt idx)
```
Pops a value off the stack and puts it in the requested table at the requested index.  
Essentially ```t[idx] = value```. May trigger a "newindex" metamethod.  
[[lua_seti|https://www.lua.org/manual/5.4/manual.html#lua_seti]]

Args:
- int tableIdx: The index of the table
- LuaInt idx: The index in the table to set

Stack:
- (-1): Value

----
#### set key
```C++
void set(int tableIdx, const std::string& key)
```
Pops a value off the stack and puts it in the requested table at the requested key.  
Essentially ```t[key] = value```. May trigger a "newindex" metamethod.  
[[lua_setfield|https://www.lua.org/manual/5.4/manual.html#lua_setfield]]

Args:
- int tableIdx: The index of the table
- string key: The key in the table to set

Stack:
- (-1): Value

----
#### set_raw
```C++
void set_raw(int tableIdx)
```
Pops two items off the stack and places the entry into the requested table.
Similar to ``` set(tableIdx) ``` but does not use metamethods.  
[[lua_rawset|https://www.lua.org/manual/5.4/manual.html#lua_rawset]]

Args:
- int tableIdx: The index of the table

Stack:
- (-1): Value
- (-2): Key

----
#### set_raw index
```C++
void set_raw(int tableIdx, LuaInt idx)
```
Pops a value off the stack and puts it in the requested table at the requested index.
Similar to ``` set(tableIdx, idx) ``` but does not use metamethods.  
[[lua_rawseti|https://www.lua.org/manual/5.4/manual.html#lua_rawseti]]

Args:
- int tableIdx: The index of the table
- LuaInt idx: The index in the table to set

Stack:
- (-1): Value

----
#### set_raw pointer
```C++
void set_raw(int tableIdx, const void* p)
```
Pops a value off the stack and puts it in the requested table using the passed pointer as an *index*.
Does not use metamethods.  
[[lua_rawsetp|https://www.lua.org/manual/5.4/manual.html#lua_rawsetp]]

Args:
- int tableIdx: The index of the table
- void\* p: The pointer to use as index

Stack:
- (-1): Value

----
#### set_metatable
```C++
void set_metatable(int tableIdx)
```
Pops a table off the stack and sets it as the metatable in the requested table.  
[[lua_setmetatable|https://www.lua.org/manual/5.4/manual.html#lua_setmetatable]]

Args:
- int tableIdx: The index of the table

Stack:
- (-1): The new metatable

----
#### set_iUserVal
```C++
bool set_iUserVal(int udIdx, int n)
```
Pops a value off the stack and sets it as the n-th value in the requested full userdata.  
[[lua_setiuservalue|https://www.lua.org/manual/5.4/manual.html#lua_setiuservalue]]

Args:
- int udIdx: The index of the full userdata to edit
- int n: The index inside the userdata to place the value

Stack:
- (-1): The new data

Return:
- True if the userdata contains the requested index (n), else false.

----


