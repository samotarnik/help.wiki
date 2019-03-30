## preface
* created in sept. 2007 by griesemer, pike and thompson at google. announced in 2009.
* from C: expression syntax, control-flow statements, basic data types, call-by-value parameter passing, pointers and emphasis on programs that compile to efficient machine code and cooperate naturally with the abstractions of current operating systems.
* from modula-2/oberon: packages, syntax for packages, imports, (method) declarations.
* from CSP/squak: goroutines and channels.
* from Scheme: lexical scoping.

## 1 tutorial
* Go _package_ consists of one or more `.go` files in a single directory.
* newlines following certain tokens are converted into semicolons, so where newlines are placed matters to proper parsing of Go code.
* `os` package provides functions and values for dealing with the operating system in a platform-independent fashion.
* comments: from `//` to the end of the line is ignored (i.e. a comment).
* if a variable is not explicitly initialized. it is _implicitly initialized_ to the _zero value_ for its type (`0` for numbers, `""` for strings).
* increment statements: postfix only (`++i` is illegal) and statements only, not expressions (`j = i++` is illegal).
* unused local variables are not allowed. whenever syntax requires a variable name but program logic does not use the _blank identifier_ `_`.
* order of map iteration (`range`) is not specified but in practice it is random, varying from one run to another.
* functions and other package-level entities can be declared in any order (invocations can precede definitions).
* conversions a.k.a. _verbs_ (conversion character following a percent sign):

| `%d` | decimal integer|
|---|---|
| `%x`,`%o`,`%b` | integer in hexadecimal, octal, binary | 

