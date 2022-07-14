# sled
### functions
Opens new database or returns exsisting handle
```lua
sled.Open(dbname)
```
Creates new buffer object.
Accepts buffer size as integer or string as initial data.
```lua
sled.Buffer(buffer size or data)
```

# csldb ([Db](https://docs.rs/sled/latest/sled/struct.Db.html))
Database object.
### methods
Returns tree name.  
For `csldb` object it will always return `__sled__default`.
```lua
csldb:Name()
```
Clears all data from tree.
```lua
csldb:Clear()
```
Retrives data from tree.  
If data is valid, will return `string`, othervise `nil` is returned
```lua
csldb:Get(key)
```
Retrives data from tree.  
Uses `struct` as data structure description. If data does not exsist, will return `nil`. Othervise, it will try to unpack data.  
Supports everything from [`Format Strings for Pack and Unpack`](https://www.lua.org/manual/5.3/manual.html#6.4.2) except `iIzxX!` options.  
May throw an error.
```lua
csldb:GetStruct(key, struct)
```
Inserts data into tree.
```lua
csldb:Insert(key, data)
```
Inserts structured data into tree.  
Supports everything from [`Format Strings for Pack and Unpack`](https://www.lua.org/manual/5.3/manual.html#6.4.2) except `iIzxX!` options.  
```lua
csldb:InsertStruct(key, struct, data)
```
Removes key from db.
```lua
csldb:Remove(key)
```
Returns iterator that iterates over range of keys.  
This range is inclusive. This means, `end_key` will be included in end result. (If it exists)
```lua
csldb:Range(start_key, end_key)
```
Returns iterator that will iterate over all keys with specified prefix
```lua
csldb:ScanPrefix(key_prefix)
```
Returns iterator that will iterate over all tree names. Including default one (`__sled__default`).
```lua
csldb:TreeNames()
```
Opens or returns exsisting tree
```lua
csldb:OpenTree(tree_name)
```
Generates unique ID
```lua
csldb:GenerateID()
```
Exports whole database into string.   
Use this only if you want to migrate to newer version of sled.
```lua
csldb:Export()
```
Imports data from string that you have previously retrieved from `csldb:Export()` call.   
DO NOT USE THIS FUNCTION IF YOUR DB ALREADY HAS ANY DATA, OR ELSE THIS WILL CRASH YOUR SERVER.
```lua
csldb:Import(data)
```

# cslt ([Tree](https://docs.rs/sled/latest/sled/struct.Tree.html))
Database object.
### methods
Returns tree name.
```lua
csldb:Name()
```
Clears all data from tree.
```lua
csldb:Clear()
```
Retrives data from tree.  
If data is valid, will return `string`, othervise `nil` is returned
```lua
csldb:Get(key)
```
Retrives data from tree.  
Uses `struct` as data structure description. If data does not exsist, will return `nil`. Othervise, it will try to unpack data.  
Supports everything from [`Format Strings for Pack and Unpack`](https://www.lua.org/manual/5.3/manual.html#6.4.2) except `iIzxX!` options.  
May throw an error
```lua
csldb:GetStruct(key, struct)
```
Inserts data into tree.
```lua
csldb:Insert(key, data)
```
Inserts structured data into tree.  
Supports everything from [`Format Strings for Pack and Unpack`](https://www.lua.org/manual/5.3/manual.html#6.4.2) except `iIzxX!` options.
```lua
csldb:InsertStruct(key, struct, data)
```
Removes key from db.
```lua
csldb:Remove(key)
```
Returns iterator that iterates over range of keys.  
This range is inclusive. This means, `end_key` will be included in end result. (If it exists)
```lua
csldb:Range(start_key, end_key)
```
Returns iterator that will iterate over all keys with specified prefix
```lua
csldb:ScanPrefix(key_prefix)
```
