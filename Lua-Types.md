This section covers the various Lua datatypes available.

See [[Lua Manual section 2.1|https://www.lua.org/manual/5.4/manual.html#2.1]] for detailed info

---

### There are ten datatypes defined in Lua. Saturn defines these in an enum named LuaType.  
**Nil** - Synonymous with null, and other such types.  
**None** - Not a true datatype, typically reserved for when a stack index is invalid.  
**Bool** - A single boolean value.  
**Number** - A number, can internally be either an integer or floating point. Can also be NaN.  
**String** - A string, hopefully without knots.  
**Function** - A single function. **This type is returned for both C++ and Lua functions**.  
**Table** - A single table. Lua's name for objects.  
**UserData** - Allows arbitrary C++ data to be stored in Lua variables. See Lua Manual for more info.  
**Pointer** - In Lua's terminology, a "light userdata" which is simply a C pointer.  
**Thread** - A single thread of execution.  

### There are only a few datatypes that you will actually be touching in C++:  
**LuaNum**: Typically a ```double```  
**LuaInt**: Typically a ```long long```  
**LuaUInt**: Typically an ```unsigned long long```  
**LuaCFunc**: A C++ function pointer that Lua can call, defined as ```int (*)(lua_State*)```


