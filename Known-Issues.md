## Remainder operator is incorrectly named modulus

## Operators `&&` and `||` have the same precedence

Note: Need to research how precedence and associativity differs from order of evaluation.

C++ links describing the 2:
* [Precedence and Associativity](https://en.cppreference.com/w/cpp/language/operator_precedence)
* [Order of Evaluation](https://en.cppreference.com/w/cpp/language/eval_order)

## Can't call functions as statements
```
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
var x u32 = 12;
```