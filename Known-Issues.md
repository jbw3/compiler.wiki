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

## Sign of binary expressions with literals is not correct
```
# test sign of subtraction
var v1 i16 = (0 - 4222987038693563733) / 177707610421245859;
```

## LLVM folds constants differently than the compiler
Evaluate constants instead of generating IR
```
# This prints 0 instead of -46
printi(cast(i8, 1234.0));
```
