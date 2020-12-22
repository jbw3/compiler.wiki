## Operators `&&` and `||` have the same precedence

Note: Need to research how precedence and associativity differs from order of evaluation.

C++ links describing the 2:
* [Precedence and Associativity](https://en.cppreference.com/w/cpp/language/operator_precedence)
* [Order of Evaluation](https://en.cppreference.com/w/cpp/language/eval_order)

## Numeric literals' sizes are not checked
```
var x i64 = 123456789123456789123456789;
```

## Unary expressions are not evaluated for integer literals
```
# This will not compile
var a i8 = !200;
```

## Nested arrays of integer literals do not work
```
var err [[i32]] = [[1, 2], [3, 4]];
```

## Cannot assign min signed integer value
```
# This will not compile
var err i8 = -128;
```

## Scope requires semicolon

A nested scope currently requires a semicolon at the end.
This should not be necessary.

## Some syntax tree nodes should not be expressions

* break
* continue
* return
* var

## Dereference operator after branch is treated as binary operator

```
fun error(a i32, p &i32)
{
    if a < 0
    {
        return;
    }

    *p = a;
}
```
