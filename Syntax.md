# Keywords

* `bool` - Boolean type
* `else` - Start of else block
* `fun` - Function definition
* `i32` - Signed 32-bit integer type
* `if` - Start of if block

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
```
fun add(num1 i32, num2 i32) i32
    num1 + num2
```

Note that functions need not be defined before they are used within a file.
Thus, the following is valid:
```
fun add2(num i32) i32
    add(num, 2)

fun add(num1 i32, num2 i32) i32
    num1 + num2
```