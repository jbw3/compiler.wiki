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

# Integer Literals

Support the following bases:
* 2 - `0b01`
* 8 - `0o01234567`
* 10 - `0123456789`
* 16 - `0x0123456789abcDEF`

What character should be used as a separator? I'm leaning toward an underscore (`_`):
```
12_345
0x1234_abcd
0o_370_732
```

# Namespaces

```
namespace Level1
{
    namespace Level2
    {
    }
}

namespace Level1.Level2
{
}
```

# Division

I'm thinking about implementing division similar to Python 3.
The `/` operator will always return a floating point number, even if its operands are integers.
The `//` operator would be added to denote integer division.
I think this would make division less error prone and the syntax more explicit.
However, it's not obvious what type of floating point number should be returned by integer division (single or double precision).

# Approximately equal operator

I had an idea for an "approximately equal" operator.
The main use case would be for comparing floating-point numbers to see if they are close to being equal within some small value (usually denoted epsilon).
The intent is to replace expressions like `fabs(x - y) < 0.001` that are common in C.
The thing that would make this operator slightly odd is that it would need 3 operators:
the two numbers being compared and the epsilon.
I'm thinking the syntax would somewhat resemble C's ternary operator:
```
x ~= y : 0.001
```
I'm not sure if this is cool or just awkward.
Maybe it would be better to have a standard library function to do this.