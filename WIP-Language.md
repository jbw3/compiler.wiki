# Keywords

* `bool` - Boolean type
* `else` - Start of else block
* `false` - Boolean false literal
* `fun` - Function definition
* `i32` - Signed 32-bit integer type
* `if` - Start of if block
* `true` - Boolean true literal

# Operators

| Operator | Description           | Example           |
|----------|-----------------------|-------------------|
| `==`     | equal                 | `a == b`          |
| `!=`     | not equal             | `a != b`          |
| `<`      | less than             | `a < b`           |
| `<=`     | less than or equal    | `a <= b`          |
| `>`      | greater than          | `a > b`           |
| `>=`     | greater than or equal | `a >= b`          |
| `+`      | addition              | `a + b`           |
| `-`      | negation              | `-a`              |
| `-`      | subtraction           | `a - b`           |
| `*`      | multiplication        | `a * b`           |
| `/`      | division              | `a / b`           |
| `%`      | modulo                | `a % b`           |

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

Note that functions need not be defined before they are used within a file.
Thus, the following is valid:
```
fun add2(num i32) i32
{
    add(num, 2)
}

fun add(num1 i32, num2 i32) i32
{
    num1 + num2
}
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