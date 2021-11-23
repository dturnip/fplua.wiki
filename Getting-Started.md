+ Getting Started
  * [Prerequisites](https://github.com/dturnip/fplua/wiki/Getting-Started#prerequisites)
  * [Installation](https://github.com/dturnip/fplua/wiki/Getting-Started#installation)
    - [macOS/Linux](https://github.com/dturnip/fplua/wiki/Getting-Started#macoslinux)
  * [Using the Library](https://github.com/dturnip/fplua/wiki/Getting-Started#using-the-library)
    - [Individual Import](https://github.com/dturnip/fplua/wiki/Getting-Started#individual-import)
    - [Global Import](https://github.com/dturnip/fplua/wiki/Getting-Started#global-import)
  * [Examples](https://github.com/dturnip/fplua/wiki/Getting-Started#examples)

## Prerequisites

You will need to have Lua installed. Lua 5.4 is recommended.

**NOTE:** fplua is created and tested with Lua 5.4. Compatibility with prior versions of Lua hasn't been tested, but it should work. Also, if you wish to get Intellisense from your text editor/language server, you can clone this library into your project directory instead.

## Installation

### macOS/Linux

1. Create a new directory that is recognized by `package.path`
```sh
mkdir /usr/local/share/lua/5.4/fplua
```
2. Clone this library into this new directory
```sh
git clone https://github.com/dturnip/fplua.git /usr/local/share/lua/5.4/fplua
```

## Using the Library

### Individual Import
* Structures are located in `fplua.structs`
```lua
local Iterator = require("fplua.structs.iterator")
```
* Generators are located in `fplua.gens`
```lua
local range = require("fplua.gens.range")
```
* More features TBA

### Global Import
fplua provides a nifty shorthand to import everything to the global scope. If `override` is set to `true`, the global scope will be overridden. Otherwise, if there is a clashing key in the global scope, fplua will terminate the program and error what is clashing.
```lua
require("fplua")({ override = true })
```

## Examples

Filtering out evens from an array of integers
```lua
require("fplua")({ override = true })

local xs = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 }
local evens = Iterator.from(xs)
  :filter(function(x) return x % 2 == 0 end)
  :collect()
```

Taking the mean of scores
```lua
local scores = {
  { name = "A", score = 75 },
  { name = "B", score = 92 },
  { name = "C", score = 82 },
  { name = "D", score = 98 }
}

local mean = Iterator.from(scores)
  :foldl(function(acc, obj) return acc + obj.score end, 0) / #scores

assert(mean == 86.75)
```

Calculating the sum of all odds from 1 -> 1000
```lua
local sum_of_odds_to_thousand = raw_range(1, 1000, 2)
  :foldl(function(acc, x) return acc + x end, 0)

assert(sum_of_odds_to_thousand == 250000)
```