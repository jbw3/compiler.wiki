# Comments

Comments start with `#` and continue to the end of the line.
```
# This is a comment
a + b # This is another comment
```

# Integer Literals

Integer literals can be specified in the following bases: binary, octal, decimal, and hexadecimal.

Binary integer literals have a `0b` or `0B` prefix followed by one or more of the following characters: `01`.
```
0b101
0B1100
```

Octal integer literals have a `0o` or `0O` prefix followed by one or more of the following characters: `01234567`.
```
0o026
0O37
```

Decimal integer literals are a sequence of one or more of the following characters: `0123456789`.
```
1783
10456
```

Hexadecimal integer literals have a `0x` or `0X` prefix followed by one or more of the following characters: `0123456789abcdefABCDEF`.
```
0x12AE8F
0Xf273b3
```

An underscore (`_`) may be used as a separator:
```
12_345
0x1234_abcd
0o_370_732
```

# Functions

Functions are defined with the `fun` keyword followed by the function name,
an optional list of parameters in parenthesis, and the return type.
Each parameter must have its type specified after the name.
Function bodies are surrounded by curly braces.
```
fun add(num1 i32, num2 i32) i32
{
    num1 + num2
}
```

Note that functions need not be defined before they are called within a file.
Thus, the following is valid:
```
fun calculate(num i32) i32
{
    # function is called here...
    add(num, 2)
}

# ...but not defined until here
fun add(num1 i32, num2 i32) i32
{
    num1 + num2
}
```

# Variables

Variables are declared using the `var` keyword.
A variable declaration must include the variable's type and an initial value:
```
var <name> <type> = <value>;
```

Below are several examples:
```
var x i8 = 10;
var y i32 = x * 2;
var isEqual bool = (x == y);
```

# Branches

Branches are created using the `if` and `else` keywords.
Branches are expressions that evaluate to the expression of the branch taken.
```
fun myFunction(x i32, y i32, z i32) i32
{
    if x == 0
    {
        y + z
    }
    else
    {
        y - z
    }
}
```

Multiple branches may be added by using `else if` to specify more conditions.
```
fun myFunction(x i32, y i32, z i32) i32
{
    if x == 0
    {
        y + z
    }
    else if x == 1
    {
        y - z
    }
    else
    {
        y * z
    }
}
```

Notes:
* Each branch's body must be surrounded in curly braces (`{` and `}`)
* Each `if` and `else if` condition must evaluate to a boolean (`bool`) value

Since branches are expressions, they can be nested in other expressions:
```
var y i64 = 10 *
    if x < 0 { -1 }
    else if x == 0 { 0 }
    else { 1 };
```

# Loops

While loops are created using the `while` keyword:
```
var num i32 = 1;
var i i32 = 0;
while i < 10
{
    num = num * 2;
    i = i + 1;
}
```

Notes:
* Each loop's body must be surrounded in curly braces (`{` and `}`)
* Each `while` condition must evaluate to a boolean (`bool`) value

# Keywords

* `bool` - Boolean type
* `else` - Start of else block
* `false` - Boolean false literal
* `fun` - Function definition
* `i8` - Signed 8-bit integer type
* `i16` - Signed 16-bit integer type
* `i32` - Signed 32-bit integer type
* `i64` - Signed 64-bit integer type
* `if` - Start of if block
* `true` - Boolean true literal
* `u8` - Unsigned 8-bit integer type
* `u16` - Unsigned 16-bit integer type
* `u32` - Unsigned 32-bit integer type
* `u64` - Unsigned 64-bit integer type
* `var` - Declare a variable
* `while` - Start of while loop

# Operators

| Operator | Description               | Example           |
|----------|---------------------------|-------------------|
| `=`      | assignment                | `a = b`           |
| `==`     | equal                     | `a == b`          |
| `!=`     | not equal                 | `a != b`          |
| `<`      | less than                 | `a < b`           |
| `<=`     | less than or equal        | `a <= b`          |
| `>`      | greater than              | `a > b`           |
| `>=`     | greater than or equal     | `a >= b`          |
| `+`      | addition                  | `a + b`           |
| `-`      | negation (2's complement) | `-a`              |
| `-`      | subtraction               | `a - b`           |
| `*`      | multiplication            | `a * b`           |
| `/`      | division                  | `a / b`           |
| `%`      | remainder                 | `a % b`           |
| `<<`     | shift left                | `a << b`          |
| `>>`     | shift right               | `a >> b`          |
| `!`      | 1's complement            | `!a`              |
| `&`      | bitwise AND               | `a & b`           |
| `^`      | bitwise XOR               | `a ^ b`           |
| `\|`     | bitwise OR                | `a \| b`          |
| `&&`     | logical AND               | `a && b`          |
| `\|\|`   | logical OR                | `a \|\| b`        |
