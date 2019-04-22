## preface
* created in sept. 2007 by griesemer, pike and thompson at google. announced in 2009.
* from C: expression syntax, control-flow statements, basic data types, call-by-value parameter passing, pointers and emphasis on programs that compile to efficient machine code and cooperate naturally with the abstractions of current operating systems.
* from modula-2/oberon: packages, syntax for packages, imports, (method) declarations.
* from CSP/squak: goroutines and channels.
* from Scheme: lexical scoping.
* _composite types_ are types built up from simpler ones using arrays, maps, structs, slices (dynamic lists).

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

| verb | meaning |
|---|---|
| `%d` | decimal integer|
| `%x`,`%o`,`%b` | integer in hexadecimal, octal, binary | 
| `%f`,`%g`,`%e` | floating point: 3.141593, 3.141592653589793, 3.141593e+00 |
| `%t` | boolean |
| `%c` | rune (unicode code point) |
| `%s` | string |
| `%q` | quoted string "abc" or rune 'c' |
| `%v` | any value in natural format |
| `%T` | type of any value |
| `%%` | literal percent sign |

* `fmt.Println` uses "as if by `%v`" formatting.
* _escape sequences_ (e.g. `\t`, `\n`) for invisible characters.
* map is a _reference_ to the data structure created by `make`.
* _composite literal_ (e.g. `palette := []color.Color{color.Black}`) is a compact notation for instantiating any of the composite types from a sequence of element values.
* a **struct** is a group of values (usu. of different types) called _fields_ that are collected in a single object which can be treated as a unit.
* a **goroutine** is a concurrent function execution. a _channel_ is a communication mechanism that allows one goroutine to pass values of a specified type to another goroutine.
* when one goroutine sends on a channel, it blocks until another goroutine receives (attempts receive operation) at which point the value is transferred and both goroutines proceed.
* the `switch` statement does not require an operand, it can simply list cases each of which is a boolean expression.

## 2 program structure
* naming rule for functions, variables, constants, types, statement labels, packages: a name begins with a letter (i.e. anything the Unicode deems a letter) or an underscore and may have any number of additional letters, digits and underscores. names are case sensitive.
* go has 25 keywords
```
break      default      func      interface      select
case       defer        go        map            struct
chan       else         goto      package        switch
const      fallthrough  if        range          type
continue   for          import    return         var
```

* additionally, there are also **predeclared names** for built-in constants, types, functions. these are not reserved and can be used as names in declarations but this is bad practice. the overwritten name (e.g. function) becomes unavailable in the scope of the declared variable (!).
  - constants: `true  false  iota  nil`
  - types: 
  ```
  int  int8  int16  int32  int64
  uint uint8 uint16 uint32 uint64 uintptr
  float32 float64 complex64 complex128
  bool byte rune string error
  ```
  - functions: `make len cap new append copy close delete complex real imag panic recover`
* if an entity name (in a package) begins with an upper-case letter that entity is _exported_, i.e. visible and accessible outside of that package.
* package names are always in lower case.
* style: "camel case" is preferred. acronyms are always rendered in the same case (yes: `htmlEscape, escapeHTML, HTMLEscape`; no: `HtmlEscape, escapeHtml`)
* **reference types**: slice, pointer, map, channel, function.
* all variables are initialized, if not explicitly by an expression then by a **zero value**. these are
  - `0` for numbers
  - `false` for booleans
  - `""` for strings
  - `nil` for interfaces and reference types

#### pointers
* a _variable_ is a piece of storage containing a value. not all vars have names, some are identified by expressions, e.g. `x[i]`. name or expression read the value of a variable. unless they are on the left in an assignment.
