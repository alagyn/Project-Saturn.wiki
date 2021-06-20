This section covers functions related to updating values in tables.

---

```C++
void set_global(const std::string& name)
```
Pops a value off the stack and sets it to the value of the requested global variable. [[Lua API|https://www.lua.org/manual/5.4/manual.html#lua_setglobal]]

Args:
- string name: The global variable's name

---

```C++
void set_idx(int tableIdx, LuaInt idx)
```
Pops a value off the stack and puts it in the requested table at the requested index [[Lua API|https://www.lua.org/manual/5.4/manual.html#lua_seti]]

Args:
- int tableIdx: The index of the table
- LuaInt idx: The index in the table to set

---

```C++
void set_key(int tableIdx, const std::string& key)
```
Pops a value off the stack and puts it in the requested table at the requested key [[Lua API|https://www.lua.org/manual/5.4/manual.html#lua_setfield]]

Args:
- int tableIdx: The index of the table
- string key: The keyin the table to set

---

```C++
void set_key(int tableIdx)
```
Pops two items off the stack ``` TOP[value, key, ...] ``` and places the entry into the requested table [[Lua API|https://www.lua.org/manual/5.4/manual.html#lua_settable]]

Args:
- int tableIdx: The index of the table

---

```C++
void set_raw(int tableIdx)
```
Pops two items off the stack ``` TOP[value, key, ...] ``` and places the entry into the requested table. Similar to ``` set_key(idx) ``` but does not use metamethods [[Lua API|https://www.lua.org/manual/5.4/manual.html#lua_rawset]]

Args:
- int tableIdx: The index of the table


