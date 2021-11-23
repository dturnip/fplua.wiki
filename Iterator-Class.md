+ **Iterator Class**
  * [Importing](https://github.com/dturnip/fplua/wiki/Iterator-Class#importing)
  * [**Static Methods**](https://github.com/dturnip/fplua/wiki/Iterator-Class#static-methods)
    - [Iterator.from()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfromt)
    - [Iterator.zip()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorzip)
  * [**Instance Methods**](https://github.com/dturnip/fplua/wiki/Iterator-Class#instance-methods)
    - [Iterator:dbg()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratordbg)
    - [Iterator:iter()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratoriter)
    - [Iterator:collect()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorcollect)
    - [Iterator:foreach()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorforeach)
    - [Iterator:map()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratormap)
    - [Iterator:filter()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfilter)
    - [Iterator:any()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorany)
    - [Iterator:every()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorevery)
    - [Iterator:foldl()](https://github.com/dturnip/fplua/wiki/Iterator-Class#iteratorfoldl)

<hr />

## Importing

Iterator can be imported directly like so:
```lua
local Iterator = require("fplua.structs.iterator")
```

## Static Methods

### Iterator.from(t)

### Iterator.zip(...)

## Instance Methods

### Iterator:dbg()

### Iterator:iter()

### Iterator:collect()

### Iterator:foreach(fn)

### Iterator:map(fn)

### Iterator:filter(fn)

### Iterator:any(fn)

### Iterator:every(fn)

### Iterator:foldl(fn, init)