This section covers functions for pushing items onto the stack.

#### Contents
[push bool](#push-bool)  
[push LuaInt](#push-LuaInt)  
[push LuaNum](#push-LuaNum)  
[push string](#push-string)  
[push C string](#push-C-string)  
[push C string len](#push-C-string-len)  
[push function](#push-function)  
[push pointer](#push-pointer)  
[push_nil](#push_nil)  
[push_globalTable](#push_globalTable)  

---
#### push bool
```C++
void push(bool b)
```
[[lua_pushboolean|https://www.lua.org/manual/5.4/manual.html#lua_pushboolean]]

Args:
- bool b: The bool value to push.

---
#### push LuaInt
```C++
void push(LuaInt i)
```
[[lua_pushinteger|https://www.lua.org/manual/5.4/manual.html#lua_pushinteger]]

Args:
- LuaInt i: The integer value to push.

---
#### push LuaNum
```C++
void push(LuaNum n)
```
[[lua_pushnumber|https://www.lua.org/manual/5.4/manual.html#lua_pushnumber]]

Args:
- LuaNum n: The floating point number to push.

---
#### push string
```C++
void push(const std::string& s)
```
[[lua_pushstring|https://www.lua.org/manual/5.4/manual.html#lua_pushstring]]  

Args:
- string s: The string to push.

---
#### push C string
```C++
void push(const char* s)
```
[[lua_pushstring|https://www.lua.org/manual/5.4/manual.html#lua_pushstring]]  

Args:
- char* s: The null-terminated C string to push.

---
#### push C string len
```C++
void push(const char* s, size_t len)
```
[[lua_pushlstring|https://www.lua.org/manual/5.4/manual.html#lua_pushlstring]]  

Args:
- char* s: The C string to push, can contain embedded zeros
- size_t len: The length of the C string being pushed.

---
#### push function
```C++
void push(LuaCFunc f, int upValues = 0)
```
Pushes a new function to the stack. If upValues is greater than zero, also pops as many upValues from the stack  
[[lua_pushcfunction|https://www.lua.org/manual/5.4/manual.html#lua_pushcfunction]]  
[[lua_pushcclosure|https://www.lua.org/manual/5.4/manual.html#lua_pushcclosure]]  

Args:
- LuaCFunc f: The function to push
- int upValues: The number of up values to associate with this function, between 0 and 255

Stack:
- (-upValues): UpValue 0
- (-upValues + 1): UpValue 1
- (-upValues + n): UpValue n

---
#### push pointer
```C++
void push(void* p)
```
[[lua_pushlightuserdata|https://www.lua.org/manual/5.4/manual.html#lua_pushlightuserdata]]

Args:
- void* p: The pointer to push

---
#### push_nil
```C++
void push_nil()
```
Pushes a Nil to the stack  
[[lua_pushnil|https://www.lua.org/manual/5.4/manual.html#lua_pushnil]]

---
### push_globalTable
```C++
void push_globalTable()
```
Pushes the global table onto the stack  
[[lua_pushglobaltable|https://www.lua.org/manual/5.4/manual.html#lua_pushglobaltable]]

---