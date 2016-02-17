Conditional Operators
---------------------
```javascript
local x, y = 10, 20
if x == y { print("x equals y!") } // False
if x ~= y { print("x isn't equal to y!") } // True
if x and y { print("x and y are both not false!") } // True
if x or y { print("either x or y is evaluated as true") } // True
if not x { print("x is not true") } // False
```

Relational Operators
--------------------
```javascript
local x, y = 10, 20
if x < y { print("x is smaller than y") } // True
if x <= y { print("x is smaller than or equal to y") } // True
if x > y { print("x is larger than y") } // False
if x >= { print("x is larger than or equal to y") } // False
```

Increment / Decrement
---------------------

```javascript
local x = 10
x++ // Increments, or adds 1 to x.
x-- // Decrements, or subtracts 1 from x.
```
Arithmetic Operators
--------------------

```javascript
local x, y = 10
y = x + 10 // y equals x plus 10
y = x - 10 // y equals x subtracted by 10
y = x * 10 // y equals x times 10
y = x / 10 // y equals x divided by 10
y = x ^ 10 // y equals x to the power of 10
y = x % 10 // y equals x modulo 10
```

Arithmetic Assign Operators
---------------------------

```javascript
local x = 10
x += 10 // Adds 10 to x.
x -= 10 // Subtractions 10 from x.
x *= 10 // Multiplies x by 10.
x /= 10 // Divides x by 10.
x ^= 10 // x to the power of 10.
x %= 10 // x modulo 10.
```

Binary Operators
----------------

```javascript
local x, y = 10
y = x & 10 // Bitwise 'and' of x and 10.
y = x | 10 // Bitwise 'or' of x and 10.
y = x ! 10 // Bitwise 'not' of x and 10.
y = x ~ 10 // Bitwise 'xor' of x and 10.
y = x >> 10 // y becomes x shifted right by 10 bits.
y = x >>> 10 // y becomes x logically shifted right by 10 bits.
y = x << 10 // y becomes x shifted left by 10 bits.
```

Binary Assignment Operators
---------------------------

```javascript
local x = 10
x &= 10 // x equals the bitwise 'and' of x and 10.
x |= 10 // x equals the bitwise 'or' of x and 10.
x != 10 // x equals the bitwise 'not' of x and 10.
x >> 10 // x is shifted right by 10 bits.
x >>> 10 // x is logically shifted right by 10 bits.
x << 10 // x is shifted left by 10 bits.
```

Other Assignment Operators
--------------------------

```javascript
local str = "test"
str .= "ing" // Appends the string "ing" to the end of str.
```