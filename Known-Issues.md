## `!` operator can incorrectly be applied to unit type

This code crashes the compiler:
```
fun f()
{
    !g()
}

fun g()
{
}
```

## Operators `&&` and `||` have the same precedence

Note: Need to research how precedence and associativity differs from order of evaluation.

C++ links describing the 2:
* [Precedence and Associativity](https://en.cppreference.com/w/cpp/language/operator_precedence)
* [Order of Evaluation](https://en.cppreference.com/w/cpp/language/eval_order)

## Can't call functions as statements
```
# This will not compile
fun f(x i32)
{
    doStuff();
    doOtherStuff();
}
```

## Numeric literals' sizes are not checked
```
var x i64 = 123456789123456789123456789;
```

## Can't assign a numeric literal to an unsigned integer
```
# This will not compile
var x u32 = 12;
```

## Variables defined in blocks can be accessed outside of that scope
```
fun f(param1 i32) i32
{
    var x i32 =
        if param1 < 0
        {
            var y i32 = -1;
            y
        }
        else
        {
            var z i32 = 1;
            z
        };

    # y and z are accessed outside their scope,
    # but this will compile
    x + y + z
}
```