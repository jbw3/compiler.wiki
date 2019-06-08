# Introduction

The compiler executable is `wip`.

Usage: `wip <filename> [options]`

The following options are supported:
```
-h, --help             Print help message
--arch <value>         Assembly architecture
--llvm                 Output LLVM IR
--out-type <value>     Type of output: assembly, c-header, tokens, tree
-o, --output <file>    Specify name of output file
-S                     Output assembly as text
```

# Examples

Compile `test.wip` to an object file:

`wip test.wip`

Output a C/C++ header for `test.wip`:

`wip test.wip --out-type c-header`

Output LLVM IR for `test.wip`:

`wip test.wip --llvm`