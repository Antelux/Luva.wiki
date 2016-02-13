# Declaring variables

## Declaring numbers
Luva is similar to Lua in how variables are declared.
```lua
x = 10
```

You can also use the _'local'_ keyword like you would in lua as well.
```lua
local y = 20
```

Numbers can be whole, or use decimals.
```lua
local z = 30.49387
```

There's also support for hex numbers, of course.
```javascript
a = 0xFF // 255`
```

And binary numbers, as well, which use a similar notation to hex numbers.
```javascript
b = 0b1111 // This is 15. The numbers that come after can only be 1's and 0's.
```

## Declaring strings
We can declare strings using quotation marks (" or ').
```lua
local str = "I'm a string!"
```

Concatenation is also the same as it's done in Lua.
```lua
local message = "test"..."ing"
```

## Declaring booleans
Declaring booleans is done how it's done in Lua.
```lua
local b1, b2 = true, false
```

## Declaring tables.
Tables in Luva are similar to Lua, but a bit different in syntax.
```javascript
local table = [] // This creates a new, empty table.
```

We can put values in a table that are indexed by numerical order.
```javascript
local table2 = [10, 20, 30, 40, 50] // The index starts at 1, so table2[4] is 40.
```

We can also use specific numbers to index the table by.
```javascript
local table3 = [42: "Testing", 38: 125, 4389: true]
print(table3[42]) // Prints out "Testing"
```

Here's how we can index a table by strings:
```javascript
local table4 = [Hello: 123, World: 456, "2": "This is a string index, not a numerical one. The quotes are optional."]
print(table4.Hello); print(table4["World"]) // Those are the two different ways of accessing a string index.
```

Whenever we need to index a table by something else, such as another table, boolean, or expression, we enclose it with colons.
```javascript
local table5 = [:true: 1, :false: 2, :[1, 2, 3]: 456, :10 + 20 / 30: 40, :354 >> 2: 7]`
```