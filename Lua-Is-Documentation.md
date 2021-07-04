This section covers functions related to checking datatypes on the Lua Stack.  
See the [[LuaTypes documentation|Lua Types]] for more info on types.

Those of you with experience with the Lua API may be looking for the convenience functions such as
[[lua_isboolean|https://www.lua.org/manual/5.4/manual.html#lua_isboolean]]. However, the majority of these were simply macros
of ```lua_type(L, idx) == [InsertTypeHere]``` and therefore they will not be included in Saturn.

The canonical way to check for any type defined in [[the types documentation|Lua Types]] is ```ctx.type(idx) == LuaType::Type```. However, there are a few exceptions that have specific functions and are defined here.

#### Contents
[type](#type)  
[is_cFunc](#is_cFunc)  
[is_int](#is_int)  
[is_num](#is_num)  
[is_str](#is_str)  
[is_userdata](#is_userdata)  
[is_noneOrNil](#is_noneOrNil)  
[is_yieldable](#is_yieldable)  

----
#### type
```C++
LuaType type(int idx)
```
Returns the datatype of the specified index.  
[[lua_type|https://www.lua.org/manual/5.4/manual.html#lua_type]]

Args:
- int idx: The stack index to check

Return:
- The type of the item at the index

----
#### is_cFunc
```C++
bool is_cFunc(int idx)
```
Checks if the specified index is a function defined in C++.
```ctx.type()``` will return ```LuaType::Function``` for both Lua and C++ functions,
however this function only returns true if the function is defined in C++.  
[[lua_iscfunction|https://www.lua.org/manual/5.4/manual.html#lua_iscfunction]]

Args:
- int idx: the stack index to check

Return:
- True if the item at the index is a function that was defined in C++

---
#### is_int
```C++
bool is_int(int idx)
```
Checks if the specified index is an integer. ```ctx.type()``` will return ```LuaType::Number``` for any numerical value (ints and floats),
however this function only returns true if the value is a number and is represented as an integer.  
[[lua_isinteger|https://www.lua.org/manual/5.4/manual.html#lua_isinteger]]

Args:
- int idx: the stack index to check

Return:
- True if the item at the index is an integer

----
#### is_num
```C++
bool is_num(int idx)
```
Checks if the specified index is a number. This can be a numerical value (ints and floats), or a string convertible to a number.  
[[lua_isnumber|https://www.lua.org/manual/5.4/manual.html#lua_isnumber]]

Args:
- int idx: the stack index to check

Return:
- True if the item at the index is usable as a number

----
#### is_str
```C++
bool is_str(int idx)
```
Checks if the specified index is a string or a number (which is always convertible to a string).  
[[lua_isstring|https://www.lua.org/manual/5.4/manual.html#lua_isstring]]

Args:
- int idx: the stack index to check

Return:
- True if the item at the index is usable as a string

----
#### is_userdata
```C++
bool is_userdata(int idx)
```
Checks if the specified index is userdata, i.e. a pointer (light userdata) or a full userdata.  
[[lua_isuserdata|https://www.lua.org/manual/5.4/manual.html#lua_isuserdata]]

Args:
- int idx: the stack index to check

Return:
- True if the item at the index is userdata

----
#### is_noneOrNil
```C++
bool is_noneOrNil(int idx)
```
Checks if the specified index is either of type Nil, or if the index is invalid (with pseudo-type None).  
[[lua_isnoneornil|https://www.lua.org/manual/5.4/manual.html#lua_isnoneornil]]

Args:
- int idx: the stack index to check

Return: 
- True if the item at the index is of type None or the index is invalid (i.e., of type Nil)

----
#### is_yieldable
```C++
static bool is_yieldable(LuaThread t)
```
Checks if the passed thread/coroutine is able to yield.

Args:
- LuaThread t: the thread to check

Return: 
- True if the passed thread/coroutine is yieldable
