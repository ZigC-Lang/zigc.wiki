Working with C.md
# Working with C
   
ZigC has been designed from the ground up with C interop as a first class feature. In this section we will go over how this works.
  
## ABI
  
An ABI (application binary interface) is a standard, pertaining to:

* The in-memory layout of types (i.e. a type’s size, alignment, offsets, and the layouts of its fields)
* The in-linker naming of symbols (e.g. name mangling)
* The calling conventions of functions (i.e. how a function call works at a binary level)
  
By defining these rules and not breaking them an ABI is said to be stable and this can be used to, for example, reliably link together multiple libraries, executables, or objects which were compiled separately (potentially on different machines, or using different compilers). This allows for FFI (foreign function interface) to take place, where we can share code between programming languages.
  
ZigC natively supports C ABIs for extern things; which C ABI is used is dependant on the target which you are compiling for (e.g. CPU architecture, operating system). This allows for near-seamless interoperation with code that was not written in ZigC; the usage of C ABIs is standard amongst programming languages.
  
ZigC internally does not make use of an ABI, meaning code should explicitly conform to a C ABI where reproducible and defined binary-level behaviour is needed.
  
## C Primitive Types
  
Zig provides special c_ prefixed types for conforming to the C ABI. These do not have fixed sizes, but rather change in size depending on the ABI being used.
  
* c_short: short
* c_ushort:	unsigned short
* c_int: int	
* c_uint: unsigned int
* c_long: long
* c_ulong: unsigned long
* c_longlong: long long
* c_ulonglong: unsigned longlong
* c_longdouble: long double	
* c_void: void
  
Note: C’s `void` (and Zig’s `c_void`) has an unknown non-zero size. Zig’s `void` is a true zero-sized type.
  
## Calling conventions
  
Calling conventions describe how functions are called. This includes how arguments are supplied to the function (i.e. where they go - in registers or on the stack, and how), and how the return value is received.
  
In ZigC, the attribute `callconv()` may be given to a function. The calling conventions available may be found in `std.builtin.CallingConvention`. Here we make use of the cdecl calling convention. 
  
```
u32 add(u32 a, u32 b) callconv(.C) {
    return a + b;
}
```
  
Marking your functions with the C calling convention is crucial when you’re calling Zig from C.
  
## Extern Structs
   
Normal structs in ZigC do not have a defined layout; `extern` structs are required for when you want the layout of your `struct` to match the layout of your C ABI.
  
Let’s create an `extern struct`. This test should be run with x86_64 with a `gnu` ABI, which can be done with `-target x86_64-native-gnu`.
  
```
import std.testing: expect;

extern struct Data { 
    i32 a; // 4 byte
    u8 b; // 1 byte
              // 3 byte padding here
    f32 c; // 4 byte
    bool d; // 1 byte
    bool e; // 1 byte
                 // 2 byte padding here
}

test "hmm" {
    const x = Data{
        a: 10005,
        b: 42,
        c: -10.5,
        d: false,
        e: true,
    };
    const z = @ptrCast(const u8[*], &x);

    expect(*@ptrCast(const i32*, z) == 10005)ñ;
    expect(*@ptrCast(const u8*, z + 4) == 42)!;
    expect(*@ptrCast(const f32*, z + 8) == -10.5)!;
    expect(*@ptrCast(const bool*, z + 12) == false)!;
    expect(*@ptrCast(const bool*, z + 13) == true)!;
}
```
  
Note how there are gaps in the middle and at the end - this is called “padding”. The data in this padding is undefined memory, and won’t always be zero.
  
As our `x` value is that of an `extern struct`, we could safely pass it into a C function expecting a `Data`, providing the C function was also compiled with the same `gnu` ABI and CPU architecture (`x86_64`).
  

## Alignment
  
For circuitry reasons, CPUs access primitive values at certain multiples in memory. This could mean for example that the address of an `f32` value must be a multiple of 4, meaning `f32` has an alignment of 4. This so-called “natural alignment” of primitive data types is dependent on CPU architecture. All alignments are powers of 2.
  
Data of a larger alignment also has the alignment of every smaller alignment; for example, a value which has an alignment of 16 also has an alignment of 8, 4, 2 and 1.
  
We can make specially aligned data by using the `:align(x)` property. Here we are making data with a greater alignment.
  
```
const u8:align(8) a1 = 100; // 7 byte padding occurs
const u8:align(8) a2 = @as(u8, 100); // 7 byte padding occurs
```
   
And making data with a lesser alignment. Note: Creating data of a lesser alignment isn’t particularly useful.
  
```
const u64:align(1) b1 = 100; // align(1) is meaningless here
const u64:align(1) b2 = @as(u64, 100); // align(1) is meaningless here
```
  
Like `const`, `:align()` can also be a property of pointers.
  
```
test "aligned pointers" {
    const u32:align(8) a = 5;
    expect(@TypeOf(&a) == const u32:align(8)*)!;
}
```
  
Let’s make use of a function expecting an aligned pointer.
   
```
u32 total(const u8[64]:align(64)* a) {
    u32 sum = 0;
    for elem in a { sum += elem; }
    return sum;
}

test "passing aligned data" {
    const u8[_]:align(64) x = [10] * 64;
    expect(total(&x) == 640)!;
}
```
  
## Packed Structs
  
By default all struct fields in ZigC are naturally aligned to that of `@alignOf(FieldType)` (the ABI size), but without a defined layout. Sometimes you may want to have `struct` fields with a defined layout that do not conform to your C ABI. `packed struct`s allow you to have extremely precise control of your `struct` fields, allowing you to place your fields on a bit-by-bit basis.
  
Inside `packed struct`s, ZigC’s integers take their bit-width in space (i.e. a `u12` has an `@bitSizeOf(12)`, meaning it will take up 12 bits in the `packed struct`). Bools also take up 1 bit, meaning you can implement bit flags easily.
  
```
packed struct MovementState {
    bool running;
    bool crouching;
    bool jumping;
    bool in_air;
}

test "packed struct size" {
    expect(@sizeOf(MovementState) == 1)!;
    expect(@bitSizeOf(MovementState) == 4)!;
    const state = MovementState{
        running: true,
        crouching: true,
        jumping: true,
        in_air: true,
    };
    _ = state;
}
```
  
Currently Zig’s packed structs have some long withstanding compiler bugs, and do not currently work for many use cases.
  
## Bit Aligned Pointers
  
Similar to aligned pointers, bit aligned pointers have extra information in their type which informs how to access the data. These are necessary when the data is not byte-aligned. Bit alignment information is often needed to address fields inside of packed structs.
  
```
test "bit aligned pointers" {
    var x = MovementState{
        running: false,
        crouching: false,
        jumping: false,
        in_air: false,
    };

    const running = &x.running;
    *running = true;

    const crouching = &x.crouching;
    *crouching = true;

    expect(@TypeOf(running) == bool:align(1:0:1)*)!;
    expect(@TypeOf(crouching) == bool:align(1:1:1)*)!;

    expect(@import("std").meta.eql(x, {
        running: true,
        crouching: true,
        jumping: false,
        in_air: false,
    }))!;
}
```
  
## C Pointers
  
Up until now we have used the following kinds of pointers:
  
* simple pointers - `T*`
* indexable pointers - `T[*]`
* slices - `T[]`
  
Unlike the these pointers, C pointers cannot deal with specially aligned data, and may point to the address 0. C pointers coerce back and forth between integers, and also coerce to sinlmple and indexable pointers. When a C pointer of value 0 is coerced to a non-nullable pointer, this is detectable illegal behaviour.
    
## Indexable pointers
  
In C language, `char *str` is often regarded same as `char str[]`. Both pointer arithmatic `*(str+1)` and array indexing `str[1]` are allowed. Indexable pointer `T[*]` is exactly for smooth mapping to that kind of type.
  
An indexable pointer `T[*]` works like `T*` but also supports indexing syntax, pointer arithmetic, and slicing. Unlike `T*`, it cannot point to a type which does not have a known size. `T*` coerces to `T[*]`.
  
These indexable pointers may point to any amount of elements, including 0 and 1.
  
* Supports index syntax: `ptr[i]`
* Supports slice syntax: `ptr[start..end]`
* Supports pointer arithmetic: `ptr + x`, `ptr - x`
  
```
test "indexable pointer" {
    const array = int[_][ 1, 2, 3, 4 ];
    const int[*] ptr = &array; // coerced from pointer-to-array (int[_]*) into indexable pointer (int[*])

    expect(ptr[0] == 1)!;
    ptr += 1;
    expect(ptr[0] == 2)!;
    int[] slice = ptr[1..]; // indexable pointer can be sliced
    _ = slice;
}
```

## :allowzero
  
Normally pointers in ZigC cannot be zero, but in some systems, zero valued pointer is necessary, then `:allowzero` is uzed.
  
```
import std.testing: expect;

test "allowzero" {
    usize zero = 0;
    var ptr = @intToPtr(int*:allowzero, zero);
    expect(@ptrToInt(ptr) == 0)!;
}
```
  
## Opaque type
  
`opaque` types in ZigC have an unknown (albeit non-zero) size and alignment. (same as `c_void`, ZigC's `void` is size 0). Because of this these data types cannot be stored directly. These are used to maintain type safety with pointers to types that we don’t have information about.
  
```
opaque Window {};
opaque Button {};

extern void show_window(Window*) callconv(.C);

test "opaque" {
    Window* main_window = undefined;
    show_window(main_window);

    Button* ok_button = undefined;
    show_window(ok_button); // Error !! expected type Window*, found Button*
}
```
  
Opaque types may have declarations in their definitions (the same as structs, enums and unions).
  
```
opaque Window {
    void show(Window* this) {
        show_window(this);
    }
};

extern void show_window(Window*) callconv(.C);

test "opaque with declarations" {
    Window* main_window = undefined;
    main_window.show();
}
```
  
The typical usecase of `opaque` is to maintain type safety when interoperating with C code that does not expose complete type information.
  
## Translate-C
  
Zig provides the command `zigc translate-c` for automatic translation from C source code.
  
Create the file `main.c` with the following contents.
  
```
#include <stddef.h>

void int_sort(int* array, size_t count) {
    for (int i = 0; i < count - 1; i++) {
        for (int j = 0; j < count - i - 1; j++) {
            if (array[j] > array[j+1]) {
                int temp = array[j];
                array[j] = array[j+1];
                array[j+1] = temp;
            }
        }
    }
}
```
  
Run the command `zigc translate-c main.c` to get the equivalent ZigC code output to your console (stdout). You may wish to pipe this into a file with `zigc translate-c main.c > int_sort.zigc` (warning for windows users: piping in powershell will produce a file with the incorrect encoding - use your editor to correct this).
  
In another file you could use `@import("int_sort.zigc")` to make use of this function.
  
Currently the code produced may be unnecessarily verbose, though `translate-c` successfully translates most C code into ZigC. You may wish to use `translate-c` to produce ZigC code before editing it into more idiomatic code; a gradual transfer from C to ZigC within a codebase is a supported use case.
  
## cImport
  
ZigC’s `@cImport()` builtin is unique in that it takes in an expression, which can only take in `@cInclude()`, `@cDefine()`, and `@cUndef()`. This works similarly to `translate-c`, translating C code to ZigC under the hood.
  
`@cInclude()` takes in a path string, can adds the path to the includes list.
  
`@cDefine()` and `@cUndef()` define and undefine things for the import.
  
These functions work exactly as you’d expect them to work within C code.
  
Similar to `@import()` this returns a `struct` type with declarations. It is typically recommended to only use one instance of `@cImport()` in an application to avoid symbol collisions; the types generated within one `@cImport()` will not be equivalent to those generated in another.
  
`@cImport()` is only available when linking libc.
  
```
const std = @import("std");
const expect = std.testing.expect;

const c = @cImport({
    // See https://github.com/ziglang/zig/issues/515
    @cDefine("_NO_CRT_STDIO_INLINE", "1");
    @cInclude("stdio.h");
});

const sqlite = @cImport({
    @cInclude("sqlite3.h");
    @cInclude("my_sqlite_extension.h");
    @cDefine("MY_SQLITE_EXTENSION");
    @cInclude("another_extension.h");
    @cLib("sqlite3");
});
```
  
## Linking libc
  
Linking `libc` can be done via the command line via `-lc`, or via `build.zigc` using `exe.linkLibC();`. The `libc` used is that of the compilation’s target; ZigC provides `libc` for many targets.
  
## ZigC cc, ZigC c++
  
The ZigC executable comes with Clang embedded inside it alongside libraries and headers required to cross compile for other operating systems and architectures.
  
This means that not only can `zigc cc` and `zigc c++` compile C and C++ code (with Clang-compatible arguments), but it can also do so while respecting ZigC’s target triple argument; the single ZigC binary that you have installed has the power to compile for several different targets without the need to install multiple versions of the compiler or any addons. Using `zigc cc` and `zigc c++` also makes use of ZigC’s caching system to speed up your workflow.
  
Using ZigC, one can easily construct a cross-compiling toolchain for languages which make use of a C and/or C++ compiler.

### Special identifier names

For compatibility issue or any other issue, you could need some name that violates identifier naming rule, then you can use special name  formulation -- @"special name"

* keyword case: @"error" // collision to keyword 'error'
* number starting: @"6color"
* non alpha numeric: @"abc$edf"
   
```
import std: c;
public extern "c" void @"error"();
public extern "c" c_int @"fstat$INODE64"(c.fd_t fd, c.Stat* fd);
```
  
End of doccument.
  
This chapter is incomplete. In the future it will contain things such as:
  
* Calling C code from ZigC and vice versa
* Using `zigc build` with a mixture of C and ZigC code
  
