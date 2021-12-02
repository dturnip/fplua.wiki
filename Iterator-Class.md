+ **Iterator Class**
  * [Importing](https://github.com/dturnip/fplua/wiki/Iterator-Class#importing)
  * [**Static Methods**](https://github.com/dturnip/fplua/wiki/Iterator-Class#static-methods)
    - [Iterator.from()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfromt)
    - [Iterator.zip()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorzip)
  * [**Instance Methods**](https://github.com/dturnip/fplua/wiki/Iterator-Class#instance-methods)
    - [Iterator:dbg()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratordbg)
    - [Iterator:iter()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratoriter)
    - [Iterator:collect()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorcollect)
    - [Iterator:foreach()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorforeachfn)
    - [Iterator:map()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratormapfn)
    - [Iterator:filter()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfilterfn)
    - [Iterator:any()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratoranyfn)
    - [Iterator:every()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratoreveryfn)
    - [Iterator:foldl()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfoldlfn-init)

<hr />

## Importing

Iterator can be imported directly like so:
```lua
local Iterator = require("fplua.structs.iterator")
```

## Static Methods

#### `Iterator.from(t)`

Instantiates a new `Iterator` from an indexable built in data structure.

| Param | Type | Desc |
|---|---|---|
| `t` | `string\|table` | Data structure to initialize an `Iterator` from

| Return | Type | Desc |
|---|---|---|
| 1. | `Iterator` | Instantiated `Iterator` from param `t` |

**Examples:**

```lua
local chars_iter = Iterator.from({ "fplua "})
local array_iter = Iterator.from({ 1, 2, 3 })
local hashm_iter = Iterator.from({ a = 1, b = 2, c = 3 })
```

#### `Iterator.zip(...)`

Instantiates a new `Iterator` where every *n-th* value contains each *n-th* value from all arguments. The length of the returned `Iterator` is truncated to the shortest collection passed as a parameter. Vararg `...` must have a "type" of String `Iterator`, Array `Iterator`, Array `table` or `string`.

| Param | Type | Desc |
|---|---|---|
| `...` | `Iterator\|table` | Varargs of collections to be zipped |

| Return | Type | Desc |
|---|---|---|
| 1. | `Iterator` | `Iterator` containing zipped values |

**Examples:**

```lua
local colours = { "red", "green", "blue" }
local hexs = { "FF0000", "00FF00", "0000FF" }

local groups = Iterator.zip(colours, hexs)
--> Iterator { { "red", "FF0000" }, { "green", "00FF00" }, { "blue", "0000FF" } }
```

## Instance Methods

#### `Iterator:dbg()`

Pretty prints an `Iterator` instance to the console.

#### `Iterator:iter()`

Returns a generic for-in iterator from an `Iterator` instance. This method is not suggested to be used directly because it does not enforce a declarative style. There are declarative methods such as `Iterator#foreach`, `Iterator#foldl`, `Iterator#filter` etc that use this method under the hood.

| Return | Type | Desc |
|---|---|---|
| 1. | `fun(t: any, k: any): any, any` | An iterator function |
| 2. | `string\|table` | The original structure of the `Iterator` |
| 3. | `number\|nil` | Iterator state |

**Examples:**

```lua
local xs = Iterator.from({ 1, 2, 3 })
local sum = 0

for x in xs:iter() do
  sum = sum + x
end

print(sum) --> 6
```

#### `Iterator:collect()`

Returns the original data structure of an `Iterator`. This can also be accessed through `self.obj` on an `Iterator`.

| Return | Type | Desc |
|---|---|---|
| 1. | `string\|table` | The original structure of the `Iterator`

**Examples:**

```lua
local words = { "hello", "fplua" }

local first_chars = Iterator.from(words)
  :map(function(s)
    return s:sub(1, 1)
  end)
  :collect() --> { 'h', 'f' }
```

#### `Iterator:foreach(fn)`

#### `Iterator:map(fn)`

#### `Iterator:filter(fn)`

#### `Iterator:any(fn)`

#### `Iterator:every(fn)`

#### `Iterator:foldl(fn, init)`