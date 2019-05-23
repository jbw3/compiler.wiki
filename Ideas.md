# Function braces

Require a function body to be surrounded in braces:
```
fun add(num1 i32, num2 i32) i32
{
    num1 + num2
}
```

# Add comments

I'm leaning toward using the `#` character to delineate comments.
The comment would continue to the end of the line.
```
# This is a comment
a + b # This is another comment
```

Do we need multi-line comments?
If so, what delimiters should we use?
Thoughts:
* `#!` and `!#`
* `#<` and `>#`
* `#(` and `)#`

```
#! This is a
multi-line comment !#
```

# Division

I'm thinking about implementing division similar to Python 3.
The `/` operator will always return a floating point number, even if its operands are integers.
The `//` operator would be added to denote integer division.
I think this would make division less error prone and the syntax more explicit.
However, it's not obvious what type of floating point number should be returned by integer division (single or double precision).