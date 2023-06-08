ZigC Basic Syntax.md

# ZigC Basic Syntax
  
## Hello world
  
ZigC's hello world is pretty much the same as C's hello world.

```
import std;

void main() {
    std.c.printf("Hello, %s!\n", "World");
}
```
  
* Function `main()` definition is very similar to C.
* Standard C functions are available in `std.c.` namespace.
* Unlike Zig, `main()` does not need to be marked as `public`.
* Unlike Zig, `printf()` or `print()` functions in ZigC's standard library accept variardic arguments, just like in C.
  
## Imports
  
ZigC does not have `#include` nor `#define`. No confusing macros. Instead, there are `import` statements in two different patterns.

```
import std; // import statement
import std.testing: expect; // same as Python's "from std.testing import expect"

const std = @import("std"); // Zig style import is also available
const expect = @import("std").testing.expect; // Zig style import is allowed
```
  
The built-in function `@import()` takes in a file, and gives you a `struct` type based on that file. All declarations labelled as `public` will end up in this `struct` type, ready for use.
  
`@import("std")` is a special case in the compiler, and gives you access to the standard library. Other @imports will take in a file path, or a package name.
  
## Statements
  
Statements end with `;`.   
  
```
import std; // import statement
const a = 3; // assignment statement
return 2; // return statement
int x = func(a); // function call and assignment statement
int add(int a, int b); // function declaration statement
int y = if (a > 3) 3 else 5; // same as C's "int y = (a > 3)? 3: 5;"
```
  
* `const a = 3;` is same as `const int a = 3;`. Types can be determined by context.
* C's ternary operator `(condition)? a: b` is not supported in ZigC. Use `if (condition) a else b` instead.
  
## Assignments, types and variables
  
Value assignment has the following syntax: `(const|var) [type] identifier = value;`.

* `const` indicates that identifier is a constant that stores a read-only value. `var` is for mutable variable. `var` can be omitted if type is explicitly given.
* `type` is a type annotation for identifier, and may be omitted if the data type of value can be determined clearly.  
  
```
const int constant = 5;  // signed 32-bit constant
uint variable = 5000; // unsigned 32-bit variable
// following three are same
var int x = 200;
int y = 200;
var z = 200;
```
  
Built-in function `@as(type, value)` performs an explicit type conversion
  
```
const inferred_constant = @as(i32, 5);
var inferred_variable = @as(u32, 5000);
```
  
* Basic types are `bool, byte, int, uint, float, long, ulong, double, isize, usize`. Each has identical alias, fixed bit sized. `u8(byte), i32(int), u32(uint), f32(float), i64(long), u64(ulong), f64(double)`. 
* Pointer sized ints are `isize` and `usize`.
  
### Pointer sized integers
  
`usize` and `isize` are given as unsigned and signed integers which are the same size as pointers.

```
// pointer sized integer
expext(@sizeOf(usize) == @sizeOf(byte*))!; // de-error operator ! means, catch(err) return err
expect(@sizeOf(isize) == @sizeOf(byte*))!;
```
  
Constants and variables must have a value. If no known value can be given, the `undefined` value may be used as long as a type annotation is provided.
  
```
const i32 a = undefined;
var u32 b = undefined;
```
  
Whenever possible, `const` variables are preferred over non-const ones.
  
## Arrays
  
Arrays are denoted by `T[N]`, where `N` is the number of elements in the array and `T` is the type of those elements. For array types, `N` may be replaced by  underline `_` to infer the size of the array.
  
To get the size of an array, simply access the array’s `.len` property.
  
```
const a = byte[5]['h', 'e', 'l', 'l', 'o'];
const b = byte[_]['w', 'o', 'r', 'l', 'd'];
const byte[_] c = ['a', 'b', 'c', 'd', 'e'];
const usize n_length = b.len; // 5
```
  
* Unlike in C, array initialization is done by array brackets `[ ... ]` not by curly braces `{ ... }`.
  
**C**
```
const a = char[5]{'h', 'e', 'l', 'l', 'o'};
const b = char[]{'w', 'o', 'r', 'l', 'd'};
const char c[] = {'a', 'b', 'c', 'd', 'e'};
const size_t n_length = sizeof(b); // 5
```
  
## Test blocks
  
ZigC supports a testing framework. You can save this as `mytest.zigc` file, and run a test by using command `zigc test mytest.zigc`.
  
Testing block has a "string literal" name.
  
**mytest.zigc**
```
import std.testing: expect;

test "simple test block" {
    expect(true)!; // ! means, on error return error
}
```
  
* `!` after `expect()` is a shorthand of `catch(err) return err`.
   
### Runtime safety 
  
ZigC provides a lot of safety, where problems may be found during execution. 
  
```
    const a = byte[3][ 1, 2, 3 ];
    var byte index = 5;
    const b = a[index]; // Runtime Error!! index out of boundary
```
  
Array size must be fixed at compile time.
  
## Slices
  
A slice `T[]` of type `T` is a pointer to a part or all of an array. A slice is produced by **slicing** operation `array[n..m]`,  creating a slice of the elements starting at `array[n]` and ending at `array[m-1]`. 
  
```
import std.testing: expect;
test "slice" {
    var array = byte[_][ 1, 2, 3, 4, 5 ];
    byte[] slice = array[1..3];
    expect(slice.len == 2)!;
    expect(slice[1] == 3)!; // ! means, catch(err) return err
}
```
  
The syntax `x[n..]` can also be used for when you want to slice to the end. Taking all of an array as a slice can be done by `array[0..]`. 
  
```
import std.testing: expect;
test "slice" {
    byte[_] array = [ 1, 2, 3, 4, 5 ];
    byte[] slice = array[1..];
    expect(slice.len == 4)!; // ! means catch(err) return err
}
```
  
### Strings as null-terminated byte array
    
Zero-terminated arrays or slices are typed as a guard sentinel `:0` like `T[_:0]`, `T[:0]`.
  
"String literal" is typed as `const byte[_:0]*` (constant pointer to a byte array, that ends with zero).
   
```
test "string" {
    const byte[_] array = [ 'h', 'e', 'l', 'l', 'o', 0, 'w', 'o', 'r', 'l', 'd', 1 ];
    const byte[:0] str1 = array[0..5:0]; // slicing with zero-termination `:0` constraint
    expect(str1.len == 5)!; 
    expect(str1[5] == 0)!; // not index out of boundary

    // coercion from const byte[:0] to const byte[]
    const byte[] str2 = "hello"; // string literal to slice (byte[])

    const byte[] str3 = array[6..11:0]; // Error!! does't meet zero termination ':0' connstraint
}
```
  

## Enums
  
ZigC's enums allow you to define types which have a restricted set of named values.
  
```
enum Direction { 
    north, south, east, west 
} // ; not required here
```
  
Enum types may have specified (integer) tag types.
  
```
enum(u2) Value { // unsigned 2-bit int
   zero, one, two 
} // ; not required here
```
  
Enum’s ordinal values start at 0. They can be accessed with the built-in function `@enumToInt()`.
  
```
test "enum" {
    expect(@enumToInt(Value.zero) == 0)!;
    expect(@enumToInt(Value.one) == 1)!;
    expect(@enumToInt(Value.two) == 2)!;
}
```
  
Values can be overridden, with the next values continuing from there.
  
```
enum(u32) Value2 {
    hundred = 100,
    thousand = 1000,
    million = 1000000,
    next, // 1000001
}

test "enum value" {
    expect(@enumToInt(Value2.hundred) == 100)!;
    expect(@enumToInt(Value2.thousand) == 1000)!;
    expect(@enumToInt(Value2.million) == 1000000)!;
    expect(@enumToInt(Value2.next) == 1000001)!;
}
```
  
## Structs 
  
Structs are ZigC's most common kind of composite data type, allowing you to define types that can store a fixed set of named fields. ZigC gives no guarantees about the in-memory order of fields in a `struct`, or its size. Like arrays, structs are also neatly constructed with `T{}` syntax. Here is an example of declaring and filling a `struct`.
  
```
struct Vec3 { 
    float x;
    float y;
    float z;
} // ; not required here

test "struct" {
    const my_vector = Vec3{ x: 0, y: 100, z: 50 }; // JSON style initialization
    _ = my_vector;
}
```
  
All fields must be given a value.
  
```
test "missing field" {
    const my_vector = Vec3{ x: 0, z: 50 }; // Error!! missing field 'y'
    _ = my_vector;
}
```
  
Fields may be given defaults:
   
```
struct Vec4 { 
    float x;
    float y;
    float z = 0; // default value 
    float w = undefined;
}

test "default" {
    const Vect4 my_vector = { x: 25, y: -50 }; // Ok, default z, w
    _ = my_vector;
}
```
  
## Unions
  
ZigC's `union`s allow you to define types which store one value of many possible typed fields; only one field may be active at one time.
  
Bare `union` types do not have a guaranteed memory layout. Because of this, bare unions cannot be used to reinterpret memory. Accessing a field in a union which is not active is detectable illegal behaviour.
  
```
union ResultU {
    long int_t;
    double float_t;
    bool bool_t;
} // ; not required here

test "union" {
    ResultU result = { int_t: 1234 };
    result.float_t = 12.34; // Error!! access of inactive union field
}
```
  
### Enum union and switch
  
Enum union is a union with enum property, and it can be switch/cased.
  
```
union(enum) TaggedU { // enum union
    byte a;
    float b;
    bool c;
}

test "enum union" {
    TaggedU value = { b: 1.5 };
    switch (value) {
        case .a: value.a += 1; // dot enum value .a
        case .b: value.b *= 2; // dot enum value .b
        case .c: value.c = !value.c;
    }
    expect(value.b == 3)!;
}
```
  
## Errors
  
An error set is like an `enum`, where each error in the set is a value. There are no exceptions in ZigC; errors are values. Let’s create an error set.
  
```
error FileOpenError {
    AccessDenied, // not ; here
    OutOfMemory,
    FileNotFound, // tailing , is allowed
} // ; not required here
```
  
Error sets coerce to their supersets.
  
```
error AllocationError {
    OutOfMemory
}

test "error set coercion" {
    const FileOpenError err = AllocationError.OutOfMemory; // coerced to superset error
    expect(err == FileOpenError.OutOfMemory)!;
}
```
   
Error sets can be merged.
  
```
error A { NotDir, PathNotFound }
error B { OutOfMemory, PathNotFound }
const C = A | B; // C is union set of A and B
```
  
`anyerror` is the global and superset of all error sets, and it can have an error from any set coerce to a value of it. Its usage should be generally avoided.
  
### Errorable types
  
An error type and a normal type can be combined with the `!` operator to form an **errorable type**. The value of these types may be either an error value, or a value of the normal type.
  
Let’s create a variable of an errorable type. Here `catch` is used for an error case to give a default value `0`.
  
```
test "errorable" {
    const u16!AllocationError maybe_error = 10; // errorable type
    const no_error = maybe_error catch 0; // on error, take 0 as value

    expect(@TypeOf(no_error) == u16)!;
    expect(no_error == 10)!;

    u16 x = maybe_error!; // if error, return that error
    // equivalent to:
    // u16 x = maybe_error catch (err) return err;
}
```

* `!` after errorable variable is a shorcut of `catch (err) return err`.
* This is same as `try ...` in Zig. 
  
## Nullable types
  
Nullables use the syntax `T?` and are used to store the data either `null`, or a value of type `T`.
  
```
test "nullable" {
    int? found_index = null; // nullable variable
    const int[_] data = [ 1, 2, 3, 4, 5, 6, 7, 8, 12 ];
    for (int i = 0; i < data.len; i += 1) {
        if (v == 10) found_index = i;
    }
    expect(found_index == null)!;
}
````
  
Nullables support the `catch(null) ...` expression, which acts when the nullable is `null`. This unwraps the nullable to its non-null type.
  
```
test "nullable" {
    float? a = null;
    float b = a catch(null) 0; // to non-null type
    expect(b == 0)!;
    expect(@TypeOf(b) == float)!;
}
```
  
### Denull operator
  

Denull operator `?` after nullable variable is a shorthand for `catch(null) unreachable`. This is used when you know it is impossible to be `null`.
  
```
test "denull operator" {
    float? a = 5; // nullable

    // These two are the same
    const b = a catch(null) unreachable;
    const c = a?; // denulling to non-null type

    expect(b == c)!;
    expect(@TypeOf(c) == float)!;
}
```
  
## Unreachable
  
`unreachable` is a way to tell compiler that certain path is impossible, and compiler utilize that information to optimize the code. In practice, `unreachable` is same as `@panic()`.
   
As it is of the type `noreturn`, it is compatible with all other types. Here it coerces to `u32`.
  
```
test "unreachable" {
    const int x = 1;
    const u32 y = if (x == 2) 5 else unreachable; // same as "y = (x == 2) ? 5: unreachable" in C
    _ = y;
}
```
  
Here is an `unreachable` being used in a `switch`.
  
```
import std.testing: expect;
byte asciiToUpper(byte x) {
    return switch (x) {
        case 'a'...'z': x + 'A' - 'a';
        case 'A'...'Z': x;
        default: unreachable; // coerced to byte
    };
}

test "unreachable case" {
    expect(asciiToUpper('a') == 'A')!;
    expect(asciiToUpper('A') == 'A')!;
}
```
  
## If conditions
  
ZigC’s basic `if` condition is simple in that it only accepts a `bool` value (of values `true` or `false`).
  
* There is no concept of true-ish or false-ish values.
* `1` is not `true` and `0` is not `false`.
  
```
test "simple if" {
    const a = true;
    u16 x = 0;
    if (a && x == 0) { // boolean expression
        x += 1; // there's no ++ in ZigC
    } else {
        x += 2;
    }
    expect(x == 1)!;
}
```
  
## Switch
  
The types of all `case` branches must coerce to the type which is being switched upon. All possible values must have an associated branch - values cannot be left out. Cases cannot fall through to other branches.
  
An example of a `switch` statement. The `default` is required to satisfy the exhaustiveness of `switch`.
  
```
test "switch" {
    i8 x = 10;
    switch (x) {
        case -1...1: { // inclusive range, including -1 and 1
            x = -x;
            x += 1;
        };
        case 10, 100: x = x / 10;
        default: {}; // cover all possible value, if not, compile error
    }
    expect(x == 1)!;
}
```
  
* Unlike in C, for a `case` branch, just one statement/block/expression is allowed. `break` is not needed for each `case`, because cases do not slip over to next case.
  

## For loops
  
Basic `for` loop, `continue` and `break` are same as in C.
  
```
test "simple for" {
    byte sum = 0;
    for (byte i = 1; i <= 20; i += 1) { // no i++ in ZigC
        if (i == 10) break;
        sum += i;
        if (i < 10) continue;
    }
    expect(sum == 45)!;
}
```
  
### Foreach-like for loops
  
`for` loops are used to iterate over arrays (and other array-like types). Here we needed to assign values to ignored variable `_`, because it's not allowed to have unused variables.
  
```
test "for each" {
    // character literals are equivalent to byte(u8) literals of ASCII code 
    const byte[_] string = [ 'a', 'b', 'c' ];

    for char in string { // foreach character in an array string
        _ = char; // _ to ignore unused var
    }

    for idx, char in string {
        _ = char;
        _ = idx; // index to char in string
    }

    for idx, _ in string {
        _ = idx;
    }

    for _ in string { }
}
```
  
For loop also operate over slices.
  
```
usize total(const byte[] values) { // values is a slice
    usize sum = 0;
    for v in values { sum += v; } // for loop over slice values
    return sum;
}
test "for each over slice" {
    const array = byte[_][1, 2, 3, 4, 5];
    const slice = array[0..3];
    expect(total(slice) == 6)!;
}
```
  
### While-like for loop
    
There's no `while (condition) {}` nor `do {} while (condition)` in ZigC. Use `for (condition) {}` instead.
  
```
int i = 0;
int sum = 0;
for ( ; i < 10; ) { // same as while (i < 10)
    sum += i;
}

for (i < 20) { // same as while (i < 20)
    sum += i;
}
```
  

## Functions
  
Functions are similar to C, but unlike in C, **function arguments are immutable**. 
  
```
void printVal(int x) {
    std.c.printf("x = %d\n", x);
    x += 1; // Error!! function argument is read-only
}
```
  
###  Naming convention
  
* Variables are `snake_case`.
* Function names are `camelCase`. 
* Data structures are `PascalCase`.
  
Here’s an example of declaring and calling a simple function.
  
```
uint addFive(uint x) {
    return x + 5;
}

test "func call" {
    const y = addFive(0);
    expect(@TypeOf(y) == u32)!; // uint is u32
    expect(y == 5)!;
}

u16 fibonacci(u16 n) {
    if (n == 0 or n == 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2); // recursion is allowed
}

test "recursion" {
    const x = fibonacci(10);
    expect(x == 55)!;
}
```
  
### Errorable functions 
  
An errorable function is a function that may return an error, and errorable return type must be marked as `!`. Return type `void!` is shortcut of `void!anyerror`.
  
On calling an errorable function, all error return must be handled. Simpliest way is to put `!` after function call like `func()!;`, which is exactly same as `func() catch(err) return err;`. This is same as `try func()` in Zig.
  
```
void! failingFunction() { // errorable return type 'void!'
    return error.Oops;
}

test "errorable func call" {
    // These two are equivalent
    failingFunction()!; // on error, return error
    failingFunction() catch(err) return err;
}
```
  
### Mandatory error handling
  
Error handling is done by `catch(err) {}` after a function call.
  
```
int!error{Oops} failFn() { // return type specifying error set
    failingFunction()!;
    return 12;
}

test "error handling" {
    int v = failFn() catch (err) {
        expect(err == error.Oops)!;
        return;
    };
    expect(v == 12)!; // is never reached
}
```
  
If error set is not fully specified for a function, type coercion happens to an error set of all possible errors from that function.
  
```
void! createFile() { // error set is not specified
    if (true) return error.Oops;
    return error.AccessDenied;
}

test "inferred error set" {
    // type coercion successfully takes place
    const void!error{Oops, AccessDenied} = createFile();

    // ZigC does not let us ignore error unions via _ = x;
    // we must handle error with "!", "catch", or "if" by any means
    _ = x catch {};
}
```
  
### Nullable functions 
  
A nullable function is a function that may return `null`, and nullable return type must be marked as `?` like `int?`.
  
On calling a nullable function, returned `null` must be handled. Simpliest way is to put `?` after function call like `func()?;`, this is exactly same as `func() catch(null) unreachable;`. This is same as `func() orelse unreachable;` in Zig.
  
```
int? nullingFunction() { // nullable type 'int?'
    return null;
}

test "nullable function call" {
    // These two are equivalent
    int a = nullingFunction()?; // on null, @panic()
    int b = nullingFunction() catch(null) unreachable;
}
```
  
### Mandatory null handling
  
Null handling is done by `catch(null) {}` after a function call.
  
```
int? nullFn() { // return type specifying nullable
    if (true) nullingFunction();
    return 12;
}

test "null handling" {
    int v = nullFn() catch (null) {
        // null handling here
        return;
    };
    expect(v == 12)!; // is never reached
}
```
  
## Defer
  
`defer` is used to execute a statement on exiting the current block.

```
test "defer" {
    i16 x = 5;
    {
        defer x += 2;
        expect(x == 5)!;
    } // deferred x += 2 takes place here
    expect(x == 7)!;
}
```
  
When there are multiple `defer`s in a single block, they are executed in reverse order.

```
test "multiple defer" {
    float x = 5;
    {
        defer x += 2;
        defer x /= 2;
    } // x /= 2 first, and then x += 2
    expect(x == 4.5)!;
}
```
  
## Pointers
  
Normal pointers in ZigC aren’t allowed to have `0` or `null` as a value, if not specified as nullable `T*?`. They follow the syntax `T*`, where `T` is the child type.
  
Referencing is done with `&variable` (address of), and dereferencing is done with `*variable`.
  
```
void increment(byte* num) { // not (byte *num)
    *num += 1;
}

test "pointer" {
    byte x = 1;
    increment(&x);
    expect(x == 2)!;
}
```
  
Trying to set a `T*` to the value `0` is detectable illegal behaviour.

```
test "null pointer" {
    u16 x = 0;
    byte* y = @intToPtr(byte*, x); // Error!! cast causes pointer to be null
    _ = y;
}
```
  
ZigC also has `const` pointers, which cannot be used to modify the referenced data. Referencing a `const` variable will yield a `const` pointer.

```
test "const pointer" {
    const byte x = 1;
    const y = &x; // y is const byte*
    *y += 1; // Error! cannot change a constant variable
}
```
  
A `T*` coerces to a `const T*`, but not vice versa.
  

  
## Comptime
  
`comptime` is a unique feature in ZigC and Zig among other languages.
  
Blocks of code may be forced to be evaluated at compile time using the `comptime` keyword. 
  
```
test "comptime" {
    var x = comptime fibonacci(10);
    _ = x;
}
```
  
### Generic constructor using comptime
  
In ZigC, types can also be values, so types can be passed to a function as parameters, and also be returned from a function as return values. Function parameters in ZigC can be tagged as being `comptime`. With these features, we can define a generic constructor.
  
Let’s make a generic constructor function that returns a composite type. 
  
```
type Matrix(comptime type T,
    comptime comptime_int width,
    comptime comptime_int height)
{
    return T[height][width]; // returns a type, it's not an array value
}

test "returning a type" {
    expect(Matrix(float, 4, 4) == float[4][4]f32)!;
}
```
  
* Notice how this function is PascalCase not camelCase, as it returns a composite data type. 
   
We can reflect upon types using the built-in `@typeInfo()`, which takes in a type and returns an enum union. This enum union type can be found in `std.builtin.TypeInfo`.
  
```
T addSmallInts(comptime type T, T a, T b) {
    return switch (@typeInfo(T)) {
        case .ComptimeInt: a + b; // dot enum value .ComptimeInt
        case .Int: if (@typeInfo(info).bits <= 16)
            a + b;
        else
            @compileError("ints too large");
        default: 
 @compileError("only ints accepted");
    };
}

test "typeinfo switch" {
    const x = addSmallInts(u16, 20, 30);
    expect(@TypeOf(x) == u16)!;
    expect(x == 50)!;
}
```
  
We can use the built-in `@Type()` function to create a type from a `@typeInfo()`. `@Type()` is implemented for most types but is notably unimplemented for enums, unions, functions, and structs.
  
Here anonymous struct syntax is used with `{}`, because the `T` in `T{}` can be inferred. Anonymous structs will be covered in detail later. In this example we will get a compile error if the `Int` tag isn’t set.
  
```
type GetBiggerInt(comptime type T) {
    return @Type({
        Int: {
            bits: @typeInfo(T).Int.bits + 1;
            signedness: @typeInfo(T).Int.signedness;
        };
    });
}

test "@Type" {
    expect(GetBiggerInt(u8) == u9)!;
    expect(GetBiggerInt(i31) == i32)!;
}
```
  
* Note that ZigC provides arbitrary bit-width ints like `i31` or `u9`, from 1-bit `i1` upto 65535-bit `i65535`.
  
Returning a `struct` type is how you make generic data structures in ZigC. The usage of `@This()` is required here, which gets the type of the innermost struct, union, or enum. Here `std.mem.eql()` is also used which compares two slices.
  
```
type Vec(
    comptime comptime_int count,
    comptime type T) 
{
    return struct {
        T[count] data;
        const ThisT = @This();

        ThisT abs(ThisT this) {
            ThisT tmp = { data: undefined };
            for i, elem in this.data {
                tmp.data[i] = if (elem < 0)
                    -elem
                else
                    elem;
            }
            return tmp;
        }

        ThisT init(ThisT[count] data) {
            return ThisT{ data: data };
        }
    };
}

import std.testing: expect;
import std.mem: eql;

test "generic vector" {
    const x = Vec(3, float).init(float[_][ 10, -10, 5 ]);
    const y = x.abs();
    expect(eql(float, &y.data, &float[_][ 10, 10, 5 ]))!;
}
```
  
The types of function parameters can also be inferred by using `anytype` in place of a type. `@TypeOf()` can then be used on the parameter.
  
```
@TypeOf(x) plusOne(anytype x) {
    return x + 1;
}

test "inferred function parameter" {
    expect(plusOne(@as(u32, 1)) == 2)!;
}
```

## Memory allocation
  
The ZigC standard library also has a General Purpose Allocator `std.heap.GeneralPurposeAllocator(conf_struct)`. This is a safe allocator which can prevent 'double-free', 'use-after-free' and can detect leaks. Safety checks and thread safety can be turned off via its configuration `struct` (left empty below). ZigC’s GPA is designed for safety over performance, but may still be many times faster than `std.heap.page_allocator`.
  
```
test "GPA" {
    std.heap.GeneralPurposeAllocator({}) gpa = {};
    const allocator = gpa.allocator();
    defer {
        const deinit_status = gpa.deinit();
        if (deinit_status == .leak) @panic("TEST FAIL");
    }

    const bytes = allocator.alloc(u8, 100)!;
    defer allocator.free(bytes);
}
```
  
End of document.
