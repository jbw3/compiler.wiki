# Introduction

The compiler executable is `wip`.

Usage: `wip <filename> [options]`

The following options are supported:
```
-h, --help             Print help message
--arch <value>         Assembly architecture
--bounds-check <value> Whether to perform array bounds checking: true, false
--color <value>        Whether to color output messages: auto, true, false
-d, --debug-info       Generate debug info
-e, --emit <value>     Output type: asm, c-header, llvm, tokens, tree
-O <value>             Optimization level: 0, 1, 2
-o, --output <file>    Specify name of output file
-t, --text             Output assembly as text
```

The `--bounds-check` option specifies whether array index bounds checking
should be performed:
* `true` - Perform bounds checking (the default)
* `false` - Do not perform bounds checking

The `--color` option specifies whether output messages
(e.g. errors and warnings) should be colored:
* `auto` - Color if printing to a terminal but not otherwise (the default)
* `true` - Color output messages
* `false` - Do not color output messages

The `--emit` option specifies the type of file to emit:
* `asm` - Assembly file (the default)
* `c-header` - C/C++ header file
* `llvm` - LLVM IR
* `tokens` - List of tokens
* `tree` - Abstract Syntax Tree (AST) in JSON format

The `-O` option is used to specify one of the following optimization levels:
* `0` - No optimization (the default)
* `1` - Basic optimization
* `2` - Aggressive optimization

# Examples

Compile `test.wip` to an object file:

`wip test.wip`

Compile `test.wip` to an object file with optimization enabled:

`wip test.wip -O 2`

Compile `test.wip` to an object file with debug info:

`wip test.wip -d`

Output a C/C++ header for `test.wip`:

`wip test.wip --emit c-header`

Output LLVM IR as text for `test.wip`:

`wip test.wip --emit llvm -t`
