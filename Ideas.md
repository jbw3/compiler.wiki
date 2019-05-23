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