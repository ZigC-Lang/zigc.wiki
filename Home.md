README.md

# What is ZigC language anyway?
  
ZigC is a C-like language with modern concepts introduced in Zig language, getting rid of  unnecessary features from C/C++, and correcting peculiarities from Zig syntax. 
  
In result, ZigC is easier than C++/Rust, faster than Go/Java, safer than C/C++, familiar than Rust/Zig, smaller than Rust/C++, and more machine friendly than C++/Rust/Go.
  
## ZigC added and following features.
  
* Simple error handling with errorable types and `catch`. Mandatory error handling. Error as return value.
* Types as values. Strong type checking, rich type reflections. 
* Allowing developers to run explicit compile time evaluation by `comptime`.
* Generics by compile time type constructor functions.
* Arbitrary bit width integers, `i1, i7, i15`, upto `i65535`.
* Safety by array boundary check, separation of indexable pointers and normal pointers, explicit nullable types, sentinel termination checks.
* General allocator to check double free, use-after-free, dangling pointer and memory leak.
* Built-in `test` blocks and `build()` framework.
* Concurrency by `async/await, suspend/resume`.
* Easy SIMD vector computation.
* Seamless embrace of C and `libc` replacement.
* Universal compiler accommodation of C and C++.
* Extensive cross compilation.

  
## ZigC removed following things from C/C++:
  
* No header files, no macros.
* Remove unnecessary loops (while/do while)
* No 'unsigned' keyword.
* Remove error prone increment/decrement '++', '--'.
* No class, no inheritance
* No operator overloading
* Remove error prone `break` from `switch case`.
  
## ZigC corrected Zig syntax as follows.
  
* Back to C like syntax from Pascal-like variable and function declaration. `int add(int x, int y) { }` instead of `fn add(x: int, y: int) int { }`.
* JSON like struct iniatialization. `{ field1: val1, field2: val2 ... }` instead of ` { .field1 = val1, .field2 = val2, ... }`.
* Array bracket `[ ]` for array initialization, instead of `{ }`.
* Simple `for` loops, removing crapy `while/for` syntax.
* Semicolon `;` within `struct/union`, instead of comma `,`.
* Back to `switch/case/default`, instead of `switch/else`.
* Non-null and non-error `'quotation`, instead of misleading `|capture|`.
* Error sets merge `A|B`, not misleading `A||B`.
* Array concat `+` and mult `*`, not misleading `++` and `**`. 
* `anyframe(return_type)` not misleading `anyframe->return_type`.
* `public`, `static` and `this`, instead of `pub` and `self`.
* Non-public `main()`, public by default.
* `!` de-error operator, not misleading `try ...`.
* `catch (null)`, instead of `orelse`.
* Remove meaningless `i0, u0`, use `void` if necessary.
* Remove meaningless `noreturn`, use `void` or `anytype` instead.
* Remove duplicate `unreachable`, use `@panic("unreachable")` instead.
* Remove `opaque, anyopaque`, use `struct(anytype)` instead.
* Variadic args for `print(), bufPrint()` in `std` library.
