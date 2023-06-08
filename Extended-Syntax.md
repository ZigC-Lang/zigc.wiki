ZigC Extended syntax.md

# Extended syntax
   
## For items in-place update
  
For iterating items in an array or slice, direct update is possible with pointered items.
  
```
test "inplace update in for" {
    int[_] array = [ 1, 2, 3 ];
    for item in array {
        item += 1;
    }
    expect(array[0] == 1)!; // original array not changed

    for *item in array { // pointered item
        *item += 1;
    }
    expect(array[0] == 2)!; // array changed
}
```
    
## Errdefer
  
`errdefer` works like `defer`, but only executing when the function is returned with an error inside of the errdefer’s block.
  
```
void!error{Oops} failingFunction() {
    return error.Oops;
}

uint problems = 98;
void! failFnCounter() {
    errdefer problems += 1;
    failingFunction()!; // here returns error, and errdeferred 'problems += 1' takes place
}

test "errdefer" {
    failFnCounter() catch (err) {
        expect(err == error.Oops)!;
        expect(problems == 99)!;
        return;
    };
}
```
  
## Enum methods
  
Methods can be given to enums. These act as namespaced functions that can be called with dot syntax.
  
```
enum Suit {
    clubs,
    spades,
    diamonds,
    hearts,
    public bool isClubs(Suit this) {
        return this == Suit.clubs;
    }
}

test "enum method" {
    // two different ways of calling method
    expect(Suit.spades.isClubs() == Suit.isClubs(.spades))!;
}
```
  
## Static enum variables
  
Enums can also be given variable or const declarations. These act as namespaced globals, and their values are unrelated and unattached to instances of the enum type.

```
enum Mode {
    static uint count = 0;
    on,
    off,
}

test "hmm" {
    Mode.count += 1;
    expect(Mode.count == 1)!;
}
```
  
## Struct methods and static variables
  
Like enums, structs may also contain function methods and static variable declarations.
  
Structs have the unique property that when given a pointer to a struct, one level of dereferencing is done automatically when accessing fields. Notice how in this example, `this.x` and `this.y` are accessed in the swap function without needing to dereference like `*this`.
  
```
struct Stuff {
    int x;
    int y;
    static int orientation = 1;
    void swap(Stuff* this) {
        const tmp = this.x; // not (*this).x
        this.x = this.y; // not (*this).y
        this.y = tmp;
    }
}

test "automatic dereference" {
    Stuff thing = { x: 10, y: 20 };
    thing.swap(); // not (&thing).swap()
    expect(thing.x == 20)!;
    expect(thing.y == 10)!;

    Stuff.orientation += 1; // not thing.orientation, because it's static
}
```
  
## Integer rules
  
ZigC supports hex, octal and binary integer literals.

```
const int decimal_int = 98222;
const byte hex_int = 0xff;
const byte another_hex_int = 0xFF;
const u16 octal_int = 0o755;
const byte binary_int = 0b11110000;
```
  
Underscores may also be placed between digits as a visual separator.
  
```
const ulong one_billion = 1_000_000_000;
const ulong binary_mask = 0b1_1111_1111;
const ulong permissions = 0o7_5_5;
const ulong big_address = 0xFF80_0000_0000_0000;
```
   
“Integer Widening” is allowed, which means that integers of a type may coerce to an integer of another type, providing that the new type can fit all of the values that the old type can.
  
```
test "integer widening" {
    const byte a = 250; // byte == u8
    const u16 b = a;
    const uint c = b; // uint == u32
    expect(c == a)!;
}
```
  
If you have a value stored in an integer that cannot coerce to the type that you want, `@intCast()` may be used to explicitly convert from one type to the other. If the value given is out of the range of the destination type, this is detectable illegal behaviour.

```
test "@intCast" {
    const ulong x = 200; // ulong == u64
    const y = @intCast(u8, x); // cast larger to small
    expect(@TypeOf(y) == u8)!;
}
```
  
### Overflow Wrapping Operator
  
Integers by default are not allowed to overflow. Overflows are detectable illegal behaviour. Sometimes being able to overflow integers in a well defined manner is wanted behaviour. For this use case, ZigC provides overflow operators.

* `+%  -%  *%  +%=  -%=  *%=`

```
test "well defined overflow" {
    byte a = 255; // byte max value
    a +%= 1; // overflow wrapping to 0
    expect(a == 0)!;
}
```
  
## Floats 
  
ZigC’s floats are strictly IEEE compliant unless `@setFloatMode(.Optimized)` is used, which is equivalent to GCC’s `-ffast-math`. Floats coerce to larger float types.
  
```
test "float widening" {
    const f16 a = 0;
    const f32 b = a;
    const f128 c = b;
    expect(c == @as(f128, a))!;
}
```

Floats support multiple kinds of literal.
  
```
const f64 floating_point = 123.0E+77;
const f64 another_float = 123.0;
const f64 yet_another = 123.0e+77;

const f64 hex_floating_point = 0x103.70p-5;
const f64 another_hex_float = 0x103.70;
const f64 yet_another_hex_float = 0x103.70P-5;
```
  
Underscores may also be placed between digits.
  
```
const f64 lightspeed = 299_792_458.000_000;
const f64 nanosecond = 0.000_000_001;
const f64 more_hex = 0x1234_5678.9ABC_CDEFp-10;
```
  
Integers and floats may be converted using the built-in functions `@intToFloat()` and `@floatToInt()`. `@intToFloat()` is always safe, whereas `@floatToInt()` is detectable illegal behaviour if the float value cannot fit in the integer destination type.
  
```
test "int-float conversion" {
    const i32 a = 0;
    const b = @intToFloat(f32, a);
    const c = @floatToInt(i32, b);
    expect(c == a)!;
}
```
  
## Labelled Blocks 
  
Blocks in ZigC are expressions and can be given labels, which are used to yield values. Here, we are using a label called `blk:`. Blocks yield values, meaning that they can be used in place of a value. The value of an empty block `{}` is a value of the type `void`.
  
```
test "labelled blocks" {
    const count = blk: {
        u32 sum = 0;
        for (u32 i = 0; i < 10; i += 1) sum += i;
        break :blk sum; // break back to :blk, yield sum as value
    };
    expect(count == 45)!;
    expect(@TypeOf(count) == u32)!;
}
```
  
This can be seen as being equivalent to C’s `i++`.
  
```
blk: {
    const tmp = i;
    i += 1;
    break :blk tmp; // break back to :blk yielding tmp
}
```
   
## Labelled Loops
  
Loops can be given labels, allowing you to break and `continue` to outer loops.
  
```
test "nested continue" {
    usize count = 0;
    outer: for _ in i32[_][ 1, 2, 3, 4, 5, 6, 7, 8 ] {
        for _ in i32[_][ 1, 2, 3, 4, 5 ] {
            count += 1;
            continue :outer;
        }
    }
    expect(count == 8)!;
}
```
  
## Loops as expressions
  
Like `return`, `break` can be used to yield a value from a loop. Loops in ZigC also have an `else` branch on loops, which is evaluated when the loop is not exited from with a `break`.
  
```
bool rangeHasNumber(usize begin, usize end, usize number) {
    return for (usiz i = begin; i < end; i += 1) {
        if (i == number) {
            break true;
        }
    } else false;
}

test "while loop expression" {
    expect(rangeHasNumber(0, 10, 3))!;
}
```
  
## If quotation
  
Payload quotation works in many places for nullables, meaning that in the event that it is non-null we can 'quote' its non-null value.
  
Here we use an if nullable payload quote; `a` and `b` are equivalent here. `if (b 'value)` quotes the value of `b` (in the cases where `b` is not `null`), and makes it available as value. The quoted value is immutable, but we can still use a pointer quote to modify the value stored in `b`.
  
```
test "if nullable payload quote" {
    const i32? a = 5; // nullable type
    if (a != null) {
        const value = a?; // denulling
        _ = value;
    }

    var i32? b = 5; // nullable
    if (b '*value) { // non-null test of nullable b, quoted pointer value is guaranteed to be non-null
        *value += 1;
    }
    expect(b? == 6)!;
}

test "nullable-if-quote" {
    usize? maybe_num = 10; // nullable type
    if (maybe_num 'n) { // non-null test of nullable maybe_num, quoted n is guarateed to be non-null
        expect(@TypeOf(n) == usize)!;
        expect(n == 10)!;
    } catch(null) {
        unreachable;
    }
}

est "errorable if quote" {
    u32!error{UnknownEntity} ent_num = 5; // errorable type
    if (ent_num 'entity) { // non-error test of errorable ent_num, quoted entity is guaranteed to be non-error
        expect(@TypeOf(entity) == u32)!;
        expect(entity == 5)!;
    } catch(err) {
        _ = err!;
        unreachable;
    }
}

``` 
  
### Quotation in switch case
  
Enum unions are unions which use an enum to detect which field is active. Here we make use of payload quotation, to switch on the enum type of a union while also quoting the value it contains. Here we use a pointer quote; quoted values are immutable, but with the `'*value` syntax we can quote a pointer to the values instead of the values themselves. This allows us to use dereferencing to mutate the original value.
  
```
union(enum) Tagged {
    u8 a;
    f32 b;
    bool c;
}

test "switch on enum union" {
    Tagged value = { b: 1.5 };
    switch (value) {
        case .a '*byte: *byte += 1;
        case .b '*float: *float *= 2;
        case .c '*b: *b = ! *b;
    }
    expect(value.b == 3)!;
}

union(enum) Info {
    u32 a;
    const byte[] b;
    void c;
    u32 d;
}

test "switch quote" {
    Info b = { a: 10 };
    const x = switch (b) {
        case .b 'str: blk: { // quoting case value as str
            expect(@TypeOf(str) == const byte[])!;
            break :blk 1; // break back to :blk, yielding 1
        },
        case .c: 2;
        // if these are of the same type, they
        // may be inside the same capture group
        case .a, .d 'num: label: {
            expect(@TypeOf(num) == u32)!;
            break :label num * 2; // break back to :label yielding num*2 as value
        };
    };
    expect(x == 20)!;
}
```


### Quotation in for loop
  
And with for (condition) loop:
  
```
u32 numbers_left = 4;
u32? eventuallyNullSequence() { // nullable function
    if (numbers_left == 0) return null;
    numbers_left -= 1;
    return numbers_left;
}

test "for null quote" {
    u32 sum = 0;
    for (eventuallyNullSequence() 'value) { // nullable function, quote non-null value
        sum += value;
    }
    expect(sum == 6)!; // 3 + 2 + 1
}

test "for nullable" {
    for (u32? i = 10; i 'num; i? -= 1) { // non-null test of nullable i, quoted num is guarateed to be non-null, decrease withe denulled i
        expect(@TypeOf(num) == u32)!;
        if (num == 1) {
            i = null;
            break;
        }
    }
    expect(i == null)!;
}

u32 numbers_left2 = undefined;
u32! eventuallyErrorSequence() { // errorable function
    return if (numbers_left2 == 0) error.ReachedZero else blk: {
        numbers_left2 -= 1;
        break :blk numbers_left2; // break back to :blk yielding numbers_left2
    };
}

test "errorable for quote" {
    u32 sum = 0;
    numbers_left2 = 3;
    for (eventuallyErrorSequence() 'value) { // non-error test of errorable function call, quoted value is non-error
        sum += value;
    } catch (err) {
        expect(err == error.ReachedZero)!;
    }
}
```
  
Nullable pointer and nullable slice types do not take up any extra memory, compared to non-nullable ones. This is because internally they use the 0 value of the pointer for `null`.
  
This is how null pointers in ZigC work - they must be unwrapped to a non-null before dereferencing, which stops null pointer dereferences from happening accidentally.
  
## Anonymous Structs
  
The `struct` type may be omitted from a struct literal `{}`. These literals may coerce to other struct types.
  
```
test "anonymous struct literal" {
    struct Point { 
        int x; 
        int y; 
    }

    Point pt { x: 13, y: 67 }; // anonymous struct literal
    expect(pt.x == 13)!;
    expect(pt.y == 67)!;
}
```
  
Anonymous structs may be completely anonymous i.e. without being coerced to another struct type.
  
```
test "fully anonymous struct" {
    try dump({
        int: @as(u32, 1234),
        float: @as(f64, 12.34),
        b: true,
        s: "hi",
    });
}

void! dump(anytype args) {
    expect(args.int == 1234)!;
    expect(args.float == 12.34)!;
    expect(args.b)!;
    expect(args.s[0] == 'h')!;
    expect(args.s[1] == 'i')!;
}
```
  
## Anonymous structs as tuples
  
Anonymous structs without field names may be created, and are referred to as tuples. These have many of the properties that arrays do; tuples can be iterated over, indexed, can be used with the concatenation(+) and multiplication(*) operators, and have a `.len` field. Internally, these have numbered field names starting at "0", which may be accessed with the special syntax ".0".
  
An inline loop must be used to iterate over the tuple here, as the type of each tuple field may differ.
  
```
test "tuple" {
    const values = {
        @as(u32, 1234),
        @as(f64, 12.34),
        true,
        "hi",
    } + {false} * 2;
    expect(values[0] == 1234)!;
    expect(values[4] == false)!;
    inline for i, v in values {
        if (i != 2) continue;
        expect(v)!;
    }
    expect(values.len == 6);
    expect(values.3[0] == 'h');
}
```
  
 
## Inline loop
  
`inline` loops are unrolled, and allow some things to happen which only work at compile time. Here we use a for, but a while works similarly.
  
```
test "inline for" {
    const types = type[_]type[ i32, f32, u8, bool ];
    usize sum = 0;
    inline for T in types { sum += @sizeOf(T) };
    expect(sum == 10)!;
}
```
  

## Labelled comptime block
  
Comptime block may be labelled, and `break` yields to the labelled block.
  
```
u16 fibonacci(u16 n) {
    if (n == 0 or n == 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

test "comptime labelled block" {
    u16 y = comptime blk: {
        break :blk fibonacci(10);
    };
    _ = y;
}
```
  
## Branching on type
  
In ZigC, types can be values.
  
```
test "branching on types" {
    const a = 5;
    type T = if (a < 10) f32 else i32;
    const T b = 5;
    expect(@TypeOf(b) == f32)!;
}
```
  
## Guard sentinel termination
  
Arrays, slices and indexable pointers may be terminated by a value of their child type. This is known as guard sentinel termination. These follow the syntax `T[N:t]`, `T[:t]`, and `T[*:t]`, where t is a value of the child type T.
  
An example of a sentinel terminated array. The built-in `@bitCast()` is used to perform an unsafe bitwise type conversion. This shows us that the last element of the array is followed by a 0 byte.
  
```
test "sentinel termination" {
    const terminated = byte[3:0][ 3, 2, 1 ];
    expect(terminated.len == 3)!;
    expect(@ptrCast(const byte[4]*, &terminated)[3] == 0);
}
```
  
### String literal
  
The types of "string literals" is `const byte[N:0]*`, where N is the length of the string. This allows string literals to coerce to sentinel terminated slices, and sentinel terminated indexable pointers. Note: string literals are UTF-8 encoded.
  
```
test "string literal" {
    expect(@TypeOf("hello") == const byte[5:0]*);
}
```

Zero-terminated indexable pointers (`byte[*:0]` and `const byte[*:0]`) perfectly model C’s strings.
  
```
test "C string" {
    const byte[*:0] = "hello"; // coercion from zero-terminated array pointer (const byte[5:0]*) to zero-terminated indexable pointer (const byte[*:0])
    byte[5] array = undefined;

    for (usize i = 0; c_string[i] != 0; i += 1) {
        array[i] = c_string[i];
    }
}
```
  
## Coercion sentinel termination to non-sentinel
  
Sentinel terminated types coerce to their non-sentinel-terminated counterparts.
  
```
test "coercion" {
    byte[*:0] a = undefined;
    const byte[*] b = a; // sentinelled indexable pointer to indexable pointer
    _ = b;

    byte[5:0] c = undefined;
    const byte[5] d = c; // sentinelled array to array
    _ = d;

    float[:0] e = undefined;
    const f = e; // sentinelled slice to slice
    _ = f;
}
```

Sentinel terminated slicing is provided which can be used to create a sentinel terminated slice with the syntax `x[n..m:t]`, where t is the terminator value. Doing this is an assertion from the programmer that the memory is terminated where it should be - getting this wrong is detectable illegal behaviour.
  
```
test "sentinel terminated slicing" {
    byte[_:0] x = [255] * 3;
    const y = x[0..3 :0];
    _ = y;
}
```
  


## Array concatenation and multiplication at compile time
  
Comptime also introduces the operators concatenation(+) and multiplication(*) for concatenating and repeating arrays and slices. These operators do not work at runtime.
  
```
test "array concatenation +" {
    byte[4] x = undefined;
    const y = x[0..];

    byte[6] a = undefined;
    const b = a[0..];

    const new = y + b; // array concatenation
    expect(new.len == 10)!;
}

test "array multiplication *" {
    const pattern = byte[_][ 0xCC, 0xAA ];
    const memory = pattern * 3; // array multiplication
    expect(eql(byte, &memory, &byte[_][ 0xCC, 0xAA, 0xCC, 0xAA, 0xCC, 0xAA ]))!;
}
```
  
## Tuples
  
Anonymous structs without field names may be created, and are referred to as tuples. These have many of the properties that arrays do; tuples can be iterated over, indexed, can be used with the concatenation(+) and multiplication(*) operators, and have a `.len` field. Internally, these have numbered field names starting at "0", which may be accessed with the special syntax `.0`
  
An inline loop must be used to iterate over the tuple here, as the type of each tuple field may differ.
  
```
test "tuple" {
    const values = {
        @as(u32, 1234),
        @as(f64, 12.34),
        true,
        "hi",
    } + {false} * 2; // tuple concat and mult
    expect(values[0] == 1234)!;
    expect(values[4] == false)!;
    inline for i, v in values {
        if (i != 2) continue;
        expect(v)!;
    }
    expect(values.len == 6)!;
    expect(values.3[0] == 'h')!;
}
```
  
## SIMD Vector
  
ZigC provides vector types for SIMD(Single Instruction Multiple Data). These are not to be conflated with vectors in a mathematical sense, or vectors like C++’s std::vector (That's ArrayList). Vectors may be created using the `@Type()` built-in we used earlier, and `std.meta.Vector` provides a shorthand for this.
  
Vectors can only have child types of booleans, integers, floats and pointers.
  
Operations between vectors with the same child type and length can take place. These operations are performed on each of the values in the `vector.std.meta.eql()` is used here to check for equality between two vectors (also useful for other types like structs).
  
```
import std.meta;
const Vector = meta.Vector;

test "vector SIMD add" {
    const @Vector(4, float) x = [ 1, -10, 20, -1 ];
    const @Vector(4, float) y = [ 2, 10, 0, 1 ];
    const z = x + y; // SIMD addition
    expect(meta.eql(z, Vector(4, float)[ 3, 0, 20, 0 ]));
}
```
  
Vectors are indexable.
  
```
test "vector indexing" {
    const @Vector(4, u8) x = [ 255, 0, 255, 0 ];
    expect(x[0] == 255)!;
}
```
  
The built-in function `@splat()` may be used to construct a vector where all of the values are the same. Here we use it to multiply a vector by a scalar.
  
```
test "vector * scalar" {
    const @Vector(3, f32) x = [ 12.5, 37.5, 2.5 ];
    const y = x * @splat(3, @as(f32, 2)); // splat creates a vector of three f32 2.0
    expect(meta.eql(y, @Vector(3, f32), [ 25, 75, 5 ]))!;
}
```
  
Vectors do not have a `.len` field like arrays, but may still be looped over. Here, `std.mem.len` is used as a shortcut for `@typeInfo(@TypeOf(x)).Vector.len`.
  
```
import std.mem.len;

test "vector looping" {
    const x = @Vector(4, u8)[ 255, 0, 255, 0 ];
    u10 sum = blk: {
        u10 tmp = 0;
        for (u8 i = 0; i < 4; i += 1) { tmp += x[i]; }
        break :blk tmp; // break back to :blk yielding tmp 
    };
    expect(sum == 510)!;
}
```
  
Vectors coerce to their respective arrays.
  
```
const f32[4] arr = @Vector(4, f32)[ 1, 2, 3, 4 ];
```
  
It is worth noting that using explicit vectors may result in slower software if you do not make the right decisions - the compiler’s auto-vectorisation is fairly smart as-is.
  
