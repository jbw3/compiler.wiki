## Extern function declarations can have duplicate parameter names

This will compile even though it should not:
```
extern fun test(x i32, x i32);
```

## Operators `&&` and `||` have the same precedence

Note: Need to research how precedence and associativity differs from order of evaluation.

C++ links describing the 2:
* [Precedence and Associativity](https://en.cppreference.com/w/cpp/language/operator_precedence)
* [Order of Evaluation](https://en.cppreference.com/w/cpp/language/eval_order)

## Variable can be used in its own definition

This will compile even though it should not:
```
var x i32 = x + 1;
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

Should syntax tree nodes have a `CanConvert()` method to check if their value can be converted to another type?
