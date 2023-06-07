How ZigC project started.md

# Life-long search for 'the' language
  
Nomota (hiongun@gmail). 

After a tragic fall, I became quadriplegic paralyzed. Here I lie in a rehabilitation hospital bed with just a single finger touching my iPhone, contemplating desperately about how I could bring the most value, even beyond my lifetime. I did everything I could do to ensure my company would endure long after I'm gone. Fortunately, my company is in trustworthy hands now, so I have no worries.
  
I love languages, both human and computer-based. Among human languages, my favorite is Esperanto, an easy language that has brought me lots of friends from all over the world.
  
Over the past 30 years, I have constantly searched for a programming language that could serve me better than C++. I sought a replacement for my mother tongue, the good old C language, as I grew tired of the complexity of C++. Simplicity has always been my top criterion.
  
Crapy languages like PHP or JavaScript never appealed to me, although I enjoy using them for personal projects. When it comes to serious work, there is no alternative to C/C++.
  
I hate the culture of complexity that surrounds Java. Why do we need such deep classes for trivial tasks?
  
Functional languages were streaked out after several times where I couldn't decipher my own codes, despite they work fine.
  
Ah, sweet Go. I adore it; it feels like Esperanto. However, in the mundane world of systems, I need something akin to English -- a language that can handle dirty jobs if necessary.
  
What about Rust? It boasts zero overhead and is touted as the safest language. It feels like the computer equivalent of Latin -- stubbornly and insanely complicated. Not my cup of tea. I hope it wouldn't pollute the industry as much as Java did. Thankfully, it seems unlikely, because it's overly difficult for most developers.
  
I find Zig's general philosophy fascinating, with its emphasis on simplicity, pragmatism, and an embrace of legacy systems. Good.
  
Andrew Kelley and his ZSF members have realized a promising new territory of computing -- systems programming in a modern language without loss of history, enabling confident and ambitious steps forward. Thank you Andrew and others.
  
I love Zig's idea of universal compiler. I love the idea about libc replacement. Comptime, error unions, and type as values are briliant ideas. Builds and tests are lovely, and extensive cross compilation is awesome. 
  
Zig is certainly 'the' language of mine.
  
But wait, Andrew, why so ugly syntax? It's about C, not Pascal nor Rust. Why Standard Library is so unordered? Looking at Zig's syntax and the Standard Library, I can feel the struggling, pragmatic evolution path of Zig. I think Standard Library needs to be rearranged, before 1.0. Terminology and documents are very mis-guiding in many ways. Sigh! 
  
## Flaws in Zig syntax
  
* Pascal-like variable declaration for a C successor language? No way.
* I want my for loop back, what's that crapy while loop, bizzare for loops?
* any what? anyerror, anytype, anyframe, anyopaque, any more?
* why ',' not ';' in struct or union?
* why not public, static, this... 
* else, orelse and else catch?, any other else?
* error set merge, why A||B not A|B? illogical.
* why array ++ array or array ** N? should be + and *.
* why . in front of {} and in so many places?
  
## Flaws in the Standard Library
  
There are full of unnecessary inconsitencies found in Standard Library. Even the most basic ones need considerable reformation. 

* Allocator should look something like this, consistently across all types of allocators.
```
    var allocator = std.heap.Allocator(.GeneralPurpose, {config_thing});
    allocator.init(init_thing);
    defer allocator.deinit();

    const memory = try allocator.alloc(u8, 100);
    defer allocator.free(memory);
```

* Current allocators in `std.heap` are full of inconsistencies. 
```
const allocator = std.heap.page_allocator; // name inconsistent
// no init(), deinit()

var fba = std.heap.FixedBufferAllocator.init(&buffer); 
const allocator = fba.allocator();
// init() but no deinit()

var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
defer arena.deinit();
const allocator = arena.allocator();

var gpa = std.heap.GeneralPurposeAllocator(.{}){}; // no init()
const allocator = gpa.allocator(); // name misleading: gpa itself is an allocator, why gpa.allocator() again?
defer gpa.deinit(); 

const allocator = std.heap.c_allocator; // name inconsistent
// no init(), deinit()
```
  
I understand why each allocator is syntaxed that way, but ... you have to go one step further, unifying upto simpler API. You smart guys, you can do better!
 
There need following rearrangements:
  
* things are not properly layered and grouped. 
* all data collections could be grouped in a proper namespace
* similar things could be grouped (fifo, packed_int_array, hash, hash_map, array_hash_map)?
* ascii, unicode, base64, json could be under one namespace
* time and tz could be merged
* c, coff, cstr could be merged
* overly explicit, mandatory allocator everywhere. Within std we need some default allocator for most programmers.
  
Certainly Standard Library should be re-ordered again, with conceptual consistency in mind. Large part of Standard Library is not properly commented yet. Automatically generated result is not very well formed.
  
In general, Zig's reference documents need a considerable rethink to revise specifically for the eyes of new commers.
  
If Zig is not targetting a niche of subculture, it needs to remove unnecessary words like "All your codebase are belong to us". It is important to let new commers feel as comfortable as possible. Do not trigger unnecessary questions. Make things as obvious as possible. 
  
## How Zig's flaws could be corrected
  
Here's how we can correct Zig's flaws peacefully.
  
* Define a more C like syntax, preserving the semantics of Zig language, call it the ZigC language. 
* ZigC's semantic behavior is exactly same as Zig, so all the existing Zig codes and libraries could be shared with no change.
* Add a ZigC parser up to AST tree, sharing all the compiler backend. Zig compiler is already multilingual. Adding a new one will not cause any problem.
* ZigC shall inherit all the tools with Zig.
* Add a ZigC Language Server, something like zls.
* Create a new reference document, especially having beginners in mind.
* Ellaborate a better set of terminology.
* Create a new set of reference documents on top of Zig Standard Library.
* Create a series of learning material.
* Improve Zig's existing documents.
  
## Terminology, similar things in similar pattern 
  
A better set of terminology is like this. Take less number of words and give patterns to analogy.

| New concepts | Preferables | What it means | Zig's words |
| --- | --- | --- |
| `int? x` | nullable | a type that can be null | optional |
| `int! x` | errorable | a type that can be an error | error union |
| `int[*] x` | indexable pointer | a pointer that can be indexed | many-item pointer |
  
Similar pattern and self-evident wording reduce brain stresses.
  
Errorables and nullables are completely similar and we can treat them that way.
  
| ZigC way | Explanation | Zig way |
| --- | --- | --- |
| `int x = b?;` | nullable, de-nulling assignment | `int x = b?;` unwrapping |
| `int x = b!; | errorable, de-erroring assignment | `int x = try b;` |
| `b?; // b catch(null) unreachable;` | shorthand | `b?; // b orelse unreachable;` |
| `b!; // b catch(err) return err;` | shorthand | `try b; // b catch(err) return err;` |
| `if (nullable 'nonnull) { } catch(null) { }` | nonnull test and quote nonnull |  `if (nullable) \|nonnull\| { } else { }` // capture |
| ` if (errorable 'nonerror) { } catch(err) { }` | nonerror test and quote nonerror | `if (errorable) \|nonerror\| { } catch(err) { }` // capture |
  
Here Zig introduced unnecessary words "unwrapping, orelse, ||capture", whilest ZigC uses self-evident words "de-nulling, de-erroring, 'quote".
  

## Quick look at ZigC language syntax
  
For a C programmer, many of the following examples look somewhat strange. But an experienced Zig programmer might immediately understand what following examples are meant to be, and how they are different from Zig.
  
```
import std;
import std.testing: expect;

void main() { // return type comes first, no public
    std.c.printf("Hello, %s %d\n", "world", 42); // variadic args, only for print()s in the standard library
}

// byte, int, uint, float, long, double just for convenience

const x = &byte[4][1, 2, 3, 4]; // array bracket for array initialization, x is of byte[4]* type
expect((*x)[0] == 1)!; // ! equals to catch(err) return err, same as try ...
int[2][3] arr = [ [ 1, 2, 3 ], [ 2, 3, 4 ] ]; // array brackets for array initialization

int y = 4;
const i3:align(4) x = 0o7_5_5; // 3-bit int and 4-byte memory alignment, octal number 

int? x = 4; // nullable int x
int y = x?; // de-null value from nullable int x, ? equals to catch(null) unreachable

int! x = 4; // errorable int x
int y = x!; // de-error value from errorable int x, ! equals to catch(err) return err, same as try ...

byte a = 'a';
byte* b = &a; // not 'byte *b'
byte *c = &a; // syntax error, must be 'byte* c', type and variable name must be separated

error A { e1, e2 }
error B { e3 }
const C = A|B; // C == error { e1, e2, e3 }; merging error sets, not A||B

byte[2] arx = [ 1, 3 ];
byte[2] ary = [ 5, 7 ];
byte[_] arz = arx + ary; // array concatenation, only in comptime
byte[_] arw = arz * 2; // array multiplication, only in comptime

int? nullable = 3;
if (nullable 'nn) { // non-null test of nullable variable, quoted nn is guarranteed to be non-null
    expect(nn == 3)!; // ! is catch(err) return err
} catch (null) { ... } // not else

int! errorable = 3;
if (errorable 'ne) { // non-error test of errorable variable, quoted ne is guarranteed to be non-error
    expect(nn == 3)!; // ! is catch(err) return err
} catch (err) { ... } // not else

for (int i = 0; i < 10; i += 1) { // yes, good old for(), Andrew! no i++
    // do somthing
} 
for item in array { // foreach
     // do something
}
for i, *item in slice { // indexed foreach, with item pointer, not &slice
   *item += 1; // contents of slice changed in place
    // do something
}

int i = 0;
for (i < 4) { // same as for( ; i < 4; ) or while (i < 4)
   i += 1;
    // do something
} else { // i == 4, else right after for loop
    // do other thing
}

// there's no while() in ZigC

int! errorable_func() {
    return error.Oops; 
}
for (errorable_func() 'ne) { // loop until error, quoted variable 'ne' is guaranteed to be non-error
     _ = ne + 1; // ne is quoted return value from errorable_func()
} catch (err) { ... } 

int? nullable_func() {
    return null;
}
for (nullable_func() 'nn) { // loop until null, quoted 'nn' is guarateed to be non null
    _ = nn + 1; // nn is quoted return value from nullable_func()
} catch (null) { ... } // not else

public packed struct A { // not pub
     byte a = 'a'; // default value
     int[3] b; // semicolon, not comma
     public static int c = 3; // static to struct A
     void print(A* this, uint x) { ... } // not self
}
A x = { a: 'a', b: [1, 2, 3] }; // JSON style initialization
expect(x.a == 'a')!; // accessing member by variable name
expect(A.c == 3)!; // accessing static member by struct name
a.print(3); // calling member function
const b = A{'a', [1, 2, 3]}; // packed struct needs not member designation

int?! func(float*? x) callconv(.C) { // return type is nullable and errorable int, follows C calling convention
     if (x 'y) { // non-null test of nullable x, quoted y is guarranteed to be non-null 
          if (*y == 3) return 2;
          else return error.ValueError;
     } catch (null) return null;
     return 0;
}

int? x = null; 
int z = x catch(null) 3; // on null, take 3 as rvalue; same as orelse 3

int! x = error.Oops; 
int z = x catch(_) 3; // on error, take 3 as rvalue;

A struct_init = { a: 3, b: [1,2,3] }; // JSON style initialization

enum Color {
     red, blue, white, // tailing comma ok
} // no semicolon ok

union(enum) B { // enum tagged union
    int a; // yes, semicolon
    uint b;
    float c;
    i32 d;
}

const array_literal = [ 3, 'a', 3.5, "abc" ]; // syntax error, array must be homogeneous
const struct_literal = { 3, 'a', 3.5, "abc" }; // a tuple struct
expect(struct_literal.1 == 3)!; // numbered member access
expect(struct_literal.2 == 'a')!;

switch (func_call()) {
     case 1...9: { a = 3; c = 4; }; // single block or single statement/expression is allowed per each case
     case 0,10,12 'x: print(x)!; // x is the quoted case value
     case 999: unreachable; // semicolon, not comma 
     default: return 10; // not else, Andrew!
}

const byte[*:0] x = "hello"; // zero terminated string
expect(x[5] == 0); // x is indexable pointer
const byte[_]* y = &"hello";
y[0] = 'a'; // syntax error, y is not an indexable pointer

if (a == 2 || (a == 4 && false)) { // good old || and &&, not and/or
}

if (1)  { } // syntax error, 1 is not boolean

const Derp = anytype {}; // instead of opaque
const Wat = anytype {}; // instead of opaque
extern void bar(Derp* d); // good old void*, type named as Derk*
void foo(Wat* w) callconv(.C) {
     bar(w); // type error, different void*
}

anyframe f = async func();
anyframe(void) ptr = &f; // not weird anyframe->void
resume ptr;
```
  
## Why new ZigC syntax?
  
Zig's syntax is not that simple. It could seem bizzare to a C/C++/Java programmer's eye. It has many modern concepts, with extended syntax, and there found a lot of strange twicks in syntax, which may propel new commers at the first sight.
  
To become a sucessful language for the next generation programming, Zig needs to embrace wider range of people. To do so, we need to make the language to be least surprizing, and as comfortable as possible. 
  
I'm dreaming of a future, where at least 10 million people speak ZigC fluently. How many do you imagine, Andrew?
  
