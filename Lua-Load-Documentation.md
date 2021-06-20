This section covers functions related to loading Lua scripts.

---

```C++
void load_file(const std::string& filename, bool init = true)
```
Attempts to load and compile the requested Lua script. If "init" is true, the script is also setup and stored in the global table. If init is false, the compiled chunk is left on the top of the stack without being executed.

Args:
- string filename: The Lua script file to load
- bool init: (Default True) Flag for if the script should also be executed/loaded into the global table

Throws:
- LuaLoadError: if error occurs during load or init

---

```C++
void load_string(const std::string& s, bool init = true)
```
Attempts to load and compile the Lua script from a string. If "init" is true, the script is also setup and stored in the global table. If init is false, the compiled chunk is left on the top of the stack without being executed.

Args:
- string s: The Lua script string to load
- bool init: (Default True) Flag for if the script should also be executed/loaded into the global table

Throws:
- LuaLoadError: if error occurs during load or init

---

```C++
void load_stdLibs()
```
Loads the Lua standard library into the global table. Only needs to be called once per context and is typically called by the LuaContext constructor.

---

```C++
void init_chunk()
```
Initializes a chunk placed at the top of the stack and removes it. Essentially just calls the chunk like a function.

Throws:
- LuaLoadError: if error occurs during load or init


