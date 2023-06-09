Standard Patterns.md

# Standard Patterns
  
Automatically generated standard library documentation can be found here. Installing ZCLS may also help you explore the standard library, which provides completions for it.
  
The ZigC standard library provides a pattern for allocating memory, which allows the programmer to choose exactly how memory allocations are done within the standard library - no allocations happen behind your back in the standard library, all allocations are explicit.
  
* General Purpose Allocator: This is a safe allocator which can prevent double-free, use-after-free and can detect leaks. 
* Page Allocator: This allocator makes an allocation by asking your OS for pages of memory.
* Fixed Buffer Allocator: This is an allocator that allocates memory into a fixed buffer, and does not make any heap allocations. 
* Arena Allocator: This allows you to `allocate()` many times and `free()` all at once.
* C Allocator: This calls C `malloc()` and `free()` directly.
  
### General Purpose Allocator
  
The ZigC standard library has a general purpose allocator (`std.heap.GeneralPurposeAllocator(conf_struct)`). This is a safe allocator which can prevent double-free, use-after-free and can detect leaks. Safety checks and thread safety can be turned off via its configuration struct (left empty below). ZigC’s GPA is designed for safety over performance, but may still be many times faster than `std.heap.page_allocator`.
  
```
test "GPA" {
    std.heap.GeneralPurposeAllocator({})  gpa = {};
    const allocator = gpa.allocator();
    defer {
        const deinit_status = gpa.deinit();
        if (deinit_status == .leak) @panic("TEST FAIL");
    }

    const bytes = allocator.alloc(u8, 100)!;
    defer allocator.free(bytes);
} // deferred free(), deinit() are called here
```
  
### Page Allocator
  
The most basic allocator is `std.heap.page_allocator`. Whenever this allocator makes an allocation it will ask your OS for entire pages of memory; an allocation of a single byte will likely reserve multiple kilobytes. As asking the OS for memory requires a system call this is also extremely inefficient for speed.
  
Here, we allocate 100 bytes as a `u8[]`. Notice how `defer` is used in conjunction with a `free()` - this is a common pattern for memory management in ZigC.
  
```
import std;
import std.testing: expect;

test "allocation" {
    const allocator = std.heap.page_allocator;

    const memory = allocator.alloc(u8, 100)!;
    defer allocator.free(memory);

    expect(memory.len == 100)!;
    expect(@TypeOf(memory) == u8[])!;
} // deferred free() called here
```
  
### Fixed Buffer Allocator
  
The `std.heap.FixedBufferAllocator` is an allocator that allocates memory into a fixed buffer, and does not make any heap allocations. This is useful when heap usage is not wanted, for example when writing a kernel. It may also be considered for performance reasons. It will give you the error OutOfMemory if it has run out of bytes.
  
```
test "fixed buffer allocator" {
    u8[1000] buffer = undefined;
    std.heap.FixedBufferAllocator fba = std.heap.FixedBufferAllocator.init(&buffer);
    const allocator = fba.allocator();

    const memory = allocator.alloc(u8, 100)!;
    defer allocator.free(memory);

    expect(memory.len == 100)!;
    expect(@TypeOf(memory) == u8[])!;
} // deferred free() called here, no deinit()
```
  
## Arena Allocator
  
`std.heap.ArenaAllocator` takes in a child allocator, and allows you to allocate many times and only free once. Here, `.deinit()` is called on the arena which frees all memory. Using `allocator.free()` in this example would be a no-op (i.e. does nothing).
   
```
test "arena allocator" {
    std.heap.ArenaAllocator arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
    defer arena.deinit();
    const allocator = arena.allocator();

    _ = allocator.alloc(u8, 1)!;
    _ = allocator.alloc(u8, 10)!;
    _ = allocator.alloc(u8, 100)!;
}
```
  
### C Allocator
  
For high performance (but very few safety features!), `std.heap.c_allocator` may be considered. This however has the disadvantage of requiring linking Libc, which can be done with `-lc`.
  
## ArrayList
  
The `std.ArrayList` is commonly used throughout ZigC, and serves as a buffer which can change in size. `std.ArrayList(T)` is similar to C++’s `std::vector<T>` and Rust’s `Vec<T>`. The `deinit()` method frees all of the ArrayList’s memory. The memory can be read from and written to via its slice field - `.items`.
  
Here we will introduce the usage of the testing allocator. This is a special allocator that only works in tests, and can detect memory leaks. In your code, use whatever allocator is appropriate.
  
```
const eql = std.mem.eql;
const ArrayList = std.ArrayList;
const test_allocator = std.testing.allocator;

test "arraylist" {
    ArrayList(u8) list = ArrayList(u8).init(test_allocator);
    defer list.deinit();
    list.append('H')!;
    list.append('e')!;
    list.append('l')!;
    list.append('l')!;
    list.append('o')!;
    list.appendSlice(" World!")!;

    expect(eql(u8, list.items, "Hello World!"))!;
}
```
  
## Filesystem
  
Let’s create and open a file in our current working directory, write to it, and then read from it. Here we have to use `.seekTo()` in order to go back to the start of the file before reading what we have written.
  
```
test "createFile, write, seekTo, read" {
    const file = std.fs.cwd().createFile(
        "junk_file.txt", { read: true },
    )!;
    defer file.close();

    const bytes_written = file.writeAll("Hello File!")!;
    _ = bytes_written;

    u8[100] buffer = undefined;
    file.seekTo(0)!;
    const bytes_read = file.readAll(&buffer)!;

    expect(eql(u8, buffer[0..bytes_read], "Hello File!"))!;
}
```
  
The functions `std.fs.openFileAbsolute()` and similar absolute functions exist, but we will not test them here.
   
We can get various information about files by using `.stat()` on them. `Stat` also contains fields for `.inode` and `.mode`, but they are not tested here as they rely on the current OS’ types.
  
```
test "file stat" {
    const file = std.fs.cwd().createFile(
        "junk_file2.txt", { read: true },
    )!;
    defer file.close();
    const stat = file.stat()!;
    expect(stat.size == 0)!;
    expect(stat.kind == .File)!;
    expect(stat.ctime <= std.time.nanoTimestamp())!;
    expect(stat.mtime <= std.time.nanoTimestamp())!;
    expect(stat.atime <= std.time.nanoTimestamp())!;
}
```
  
We can make directories and iterate over their contents. Here we will use an iterator (discussed later). This directory (and its contents) will be deleted after this test finishes.
  
```
test "make dir" {
    std.fs.cwd().makeDir("test-tmp")!;
    const iter_dir = std.fs.cwd().openIterableDir(
        "test-tmp", {},
    );
    defer {
        std.fs.cwd().deleteTree("test-tmp") catch unreachable;
    }

    _ = iter_dir.dir.createFile("x", {})!;
    _ = iter_dir.dir.createFile("y", {})!;
    _ = iter_dir.dir.createFile("z", {})!;

    usize file_count = 0;
    Iterator iter = iter_dir.iterate();
    for entry in iter.next()! {
        if (entry.kind == .File) file_count += 1;
    }

    expect(file_count == 3)!;
}
```
  
## Readers and Writers
  
`std.io.Writer` and `std.io.Reader` provide standard ways of making use of IO. `std.ArrayList(u8)` has a writer method which gives us a writer. Let’s use it.
  
```
test "io writer usage" {
    var list = ArrayList(u8).init(test_allocator);
    defer list.deinit();
    const bytes_written = list.writer().write(
        "Hello World!",
    );
    expect(bytes_written == 12)!;
    expect(eql(u8, list.items, "Hello World!"))!;
}
```
  
Here we will use a reader to copy the file’s contents into an allocated buffer. The second argument of `readAllAlloc()` is the maximum size that it may allocate; if the file is larger than this, it will return `error.StreamTooLong`.
   
```
test "io reader usage" {
    const message = "Hello File!";

    const file = std.fs.cwd().createFile(
        "junk_file2.txt", { read: true },
    );
    defer file.close();

    file.writeAll(message)!;
    file.seekTo(0)!;

    const contents = file.reader().readAllAlloc(
        test_allocator, message.len,
    );
    defer test_allocator.free(contents);

    expect(eql(u8, contents, message))!;
}
```
  
A common usecase for readers is to read until the next line (e.g. for user input). Here we will do this with the `std.io.getStdIn()` file.
  
```
const u8[]?! nextLine(anytype reader, u8[] buffer) {
    byte[] line = reader.readUntilDelimiterOrEof(
        buffer, '\n',
    )! catch(null) return null;
    // trim annoying windows-only carriage return character
    if (@import("builtin").os.tag == .windows) {
        return std.mem.trimRight(u8, line, "\r");
    } else {
        return line;
    }
}

test "read until next line" {
    const stdout = std.io.getStdOut();
    const stdin = std.io.getStdIn();

    stdout.writeAll(
        \\ Enter your name:
    )!;

    u8[100] buffer = undefined;
    const input = nextLine(stdin.reader(), &buffer)!?;
    stdout.writer().print(
        "Your name is: \"{s}\"\n",
        input
    );
}
```
  
An `std.io.Writer` type consists of a context type, error set, and a write function. The write function must take in the context type and a byte slice. The write function must also return an error union of the Writer type’s error set and the amount of bytes written. Let’s create a type that implements a writer.
  
```
// Don't create a type like this! Use an
// arraylist with a fixed buffer allocator
struct MyByteList {
    var u8[100] data = undefined; // fixed size buffer
    var u8[] items = &(u8[_])[];

    static const Writer = std.io.Writer(
        MyByteList*,
        error{EndOfBuffer},
        appendWrite,
    );

    usize!error{EndOfBuffer} appendWrite(
        MyByteList* this, const u8[] data
    ) {
        if (this.items.len + data.len > this.data.len) {
            return error.EndOfBuffer;
        }
        std.mem.copy(
            u8,
            this.data[self.items.len..],
            data,
        );
        this.items = this.data[0 .. this.items.len + data.len];
        return data.len;
    }

    Writer writer(MyByteList* this) {
        return { context: this };
    }
};

test "custom writer" {
    MyBytesList bytes = {};
    _ = bytes.writer().write("Hello")!;
    _ = bytes.writer().write("Writer!")!;
    expect(eql(u8, bytes.items, "Hello Writer!"))!;
}
```  
  
## Formatting 
  
`std.fmt` provides ways to format data to and from strings.
  
A basic example of creating a formatted string. The format string must be compile time known. The `d` here denotes that we want a decimal number.
  
```
test "fmt" {
    const string = std.fmt.allocPrint(
        test_allocator,
        "{d} + {d} = {d}",
        .{ 9, 10, 19 },
    )!;
    defer test_allocator.free(string);

    expect(eql(u8, string, "9 + 10 = 19"))!;
}
```
  
Writers conveniently have a `print()` method, which works similarly.

```
test "print" {
    var list = std.ArrayList(u8).init(test_allocator);
    defer list.deinit();
    list.writer().print(
        "{} + {} = {}",
        .{ 9, 10, 19 },
    )!;
    expect(eql(u8, list.items, "9 + 10 = 19"))!;
}
```
  
Take a moment to appreciate that you now know from top to bottom how printing 'hello world' works. `std.debug.print()` works the same, except it writes to `stderr` and is protected by a mutex.
  
```
test "hello world" {
    const out_file = std.io.getStdOut();
    out_file.writer().print(
        "Hello, {s}!\n",
        "World",
    )!;
}
```
  
We have used the `{s}` format specifier up until this point to print strings. Here we will use `{any}`, which gives us the default formatting.
   
```
test "array printing" {
    const string = std.fmt.allocPrint(
        test_allocator,
        "{any} + {any} = {any}",
         @as(const u8[], &u8[_][ 1, 4 ]),
        @as(const u8[], &u8[_][ 2, 5 ]),
        @as(const u8[], &u8[_][ 3, 9 ])
    )!;
    defer test_allocator.free(string);

    expect(eql(
        u8,
        string,
        "{ 1, 4 } + { 2, 5 } = { 3, 9 }",
    ))!;
}
```
  
Let’s create a type with custom formatting by giving it a `format()` function. This function must be marked as `public` so that `std.fmt` can access it. You may notice the usage of `{s}` instead of `{}` - this is the format specifier for strings. This is used here as `{}` defaults to array printing over string printing.
  
```
struct Person {
    const u8[] name;
    i32 birth_year;
    i32? death_year;
    public void! format(
        Person this,
        comptime const u8[] fmt,
        std.fmt.FormatOptions options,
        anytype writer,
    ) {
        _ = fmt;
        _ = options;

        writer.print("{s} ({}-", 
            self.name, self.birth_year,
        )!;

        if (this.death_year 'year) {
            writer.print("{}", year)!;
        }

        writer.writeAll(")")!;
    }
};

test "custom fmt" {
    const john = Person {
        name: "John Carmack",
        birth_year: 1970,
        death_year: null,
    };

    const john_string = std.fmt.allocPrint(
        test_allocator,
        "{s}",
        john,
    )!;
    defer test_allocator.free(john_string);

    expect(eql(
        u8,
        john_string,
        "John Carmack (1970-)",
    ))!;

    const claude = Person{
        name: "Claude Shannon",
        birth_year: 1916,
        death_year: 2001,
    };

    const claude_string = std.fmt.allocPrint(
        test_allocator,
        "{s}",
        claude,
    )!;
    defer test_allocator.free(claude_string);

    expect(eql(
        u8,
        claude_string,
        "Claude Shannon (1916-2001)",
    ))!;
}
```
  
## JSON
  
Let’s parse a json string into a `struct` type, using the streaming parser.
  
```
struct Place { 
    float lat;
    float long; 
}

test "json parse" {
    var stream = std.json.TokenStream.init(
        \\{ "lat": 40.684540, "long": -74.401422 }
    );

    const x = std.json.parse(Place, &stream, {})!;

    expect(x.lat == 40.684540)!;
    expect(x.long == -74.401422)!;
}
```
  
And using `stringify` to turn arbitrary data into a string.
  
```
test "json stringify" {
    const x = Place{
        lat: 51.997664,
        long: -0.740687,
    };

    var u8[100] buf = undefined;
    var fba = std.heap.FixedBufferAllocator.init(&buf);
    var string = std.ArrayList(u8).init(fba.allocator());
    std.json.stringify(x, {}, string.writer());

    expect(eql(u8, string.items,
        \\{"lat":5.19976654e+01,"long":-7.40687012e-01}
    ))!;
}
```
  
The json parser requires an allocator for javascript’s string, array, and map types. This memory may be freed using `std.json.parseFree`.
  
```
test "json parse with strings" {
    var stream = std.json.TokenStream.init(
        \\{ "name": "Joe", "age": 25 }
    );

    struct User { 
        u8[] name;
        u16 age;
    }

    const x = std.json.parse(
        User, &stream,
        { allocator: test_allocator },
    )!;

    defer std.json.parseFree(
        User, x,
        { allocator: test_allocator },
    );

    expect(eql(u8, x.name, "Joe"))!;
    expect(x.age == 25)!;
}
```
   
### Random Numbers
  
Here we create a new prng using a 64 bit random seed. `a, b, c`, and `d` are given `random()` values via this `prng`. The expressions giving `c` and `d` values are equivalent. `DefaultPrng` is `Xoroshiro128`; there are other `prng`s available in `std.rand`.
  
```
test "random numbers" {
    var prng = std.rand.DefaultPrng.init(blk: {
        var u64 seed = undefined;
        std.os.getrandom(std.mem.asBytes(&seed))!;
        break :blk seed; // break back to :blk yielding seed as value
    });
    const rand = prng.random();

    const a = rand.float(f32);
    const b = rand.boolean();
    const c = rand.int(u8);
    const d = rand.intRangeAtMost(u8, 0, 255);

    _ = { a, b, c, d }; // ignore unused var error
}
```
  
Cryptographically secure `random` is also available.
  
```
test "crypto random numbers" {
    const rand = std.crypto.random;

    const a = rand.float(f32);
    const b = rand.boolean();
    const c = rand.int(u8);
    const d = rand.intRangeAtMost(u8, 0, 255);

    _ = .{ a, b, c, d }; // ignore unused const error
}
```
  
## Crypto #
  
`std.crypto` includes many cryptographic utilities, including:
  

* AES (Aes128, Aes256)
* Diffie-Hellman key exchange (x25519)
* Elliptic-curve arithmetic (curve25519, edwards25519, ristretto255)
* Crypto secure hashing (blake2, Blake3, Gimli, Md5, sha1, sha2, sha3)
* MAC functions (Ghash, Poly1305)
* Stream ciphers (ChaCha20IETF, ChaCha20With64BitNonce, XChaCha20IETF, Salsa20, XSalsa20)
  
## Threads
  
While Zig provides more advanced ways of writing concurrent and parallel code, `std.Thread` is available for making use of OS threads. Let’s make use of an OS thread.
  
```
void ticker(u8 step) {
    for (true) {
        std.time.sleep(1 * std.time.ns_per_s);
        tick += @as(isize, step);
    }
}

var isize tick = 0;

test "threading" {
    var thread = std.Thread.spawn({}, ticker, {@as(u8, 1)})!;
    _ = thread;
    expect(tick == 0)!;
    std.time.sleep(3 * std.time.ns_per_s / 2);
    expect(tick == 1)!;
}
```
  
Threads, however, aren’t particularly useful without strategies for thread safety.
  
## Hash Maps
  
The standard library provides `std.AutoHashMap`, which lets you easily create a hash map type from a key type and a value type. These must be initiated with an allocator.
  
Let’s put some values in a hash map.
  
```
test "hashing" {
    struct Point {
        i32 x;
        i32 y;
    }

    var map = std.AutoHashMap(u32, Point).init(
        test_allocator,
    );
    defer map.deinit();

    map.put(1525, { x: 1, y: -4 })!;
    map.put(1550, { x: 2, y: -3 })!;
    map.put(1575, { x: 3, y: -2 })!;
    map.put(1600, { x: 4, y: -1 })!;

    expect(map.count() == 4)!;

    var sum = Point{ x: 0, y: 0 };
    var iterator = map.iterator();

    for entry in iterator.next() {
        sum.x += entry.value_ptr.x;
        sum.y += entry.value_ptr.y;
    }

    expect(sum.x == 10)!;
    expect(sum.y == -10)!;
}
```
  
`.fetchPut()` puts a value in the hash map, returning a value if there was previously a value for that key.
  
```
test "fetchPut" {
    var map = std.AutoHashMap(u8, f32).init(
        test_allocator,
    );
    defer map.deinit();

    map.put(255, 10)!;
    const old = map.fetchPut(255, 100)!;

    expect(old.?.value == 10)!;
    expect(map.get(255)? == 100)!;
}
```
  
`std.StringHashMap` is also provided for when you need strings as keys.
  
```
test "string hashmap" {
    var map = std.StringHashMap(enum { cool, uncool }).init(
        test_allocator,
    );
    defer map.deinit();

    map.put("loris", .uncool)¡;
    map.put("me", .cool)!;

    expect(map.get("me")? == .cool)!;
    expect(map.get("loris")? == .uncool)!;
}
```
  
`std.StringHashMap` and `std.AutoHashMap` are just wrappers for `std.HashMap`. If these two do not fulfil your needs, using `std.HashMap` directly gives you much more control.
  
If having your elements backed by an array is wanted behaviour, try `std.ArrayHashMap` and its wrapper `std.AutoArrayHashMap`.
  
## Stacks
  
`std.ArrayList` provides the methods necessary to use it as a stack. Here’s an example of creating a list of matched brackets.
  
```
test "stack" {
    const string = "(()())";
    var stack = std.ArrayList(usize).init(
        test_allocator,
    );
    defer stack.deinit();

    struct Pair { 
        usize open;
        close: usize;
    }
    var pairs = std.ArrayList(Pair).init(
        test_allocator,
    );
    defer pairs.deinit();

    for i, char in string {
        if (char == '(') stack.append(i)!;
        if (char == ')')
            pairs.append({
                open: stack.pop(),
                close: i,
            })!;
    }

    for i, pair in pairs.items {
        expect(std.meta.eql(pair, switch (i) {
            case 0: Pair{ open: 1, close: 2 };
            case 1: Pair{ open: 3, close: 4 };
            case 2: Pair{ open: 0, close: 5 };
            default: unreachable;
        }))!;
    }
}
```
  
## Sorting
  
The standard library provides utilities for in-place sorting slices. Its basic usage is as follows.
  
```
test "sorting" {
    var data = u8[_][ 10, 240, 0, 0, 10, 5 ];
    std.sort.sort(u8, &data, {}, comptime std.sort.asc(u8));
    expect(eql(u8, &data, &u8[_][ 0, 0, 5, 10, 10, 240 ]))!;
    std.sort.sort(u8, &data, {}, comptime std.sort.desc(u8));
    expect(eql(u8, &data, &u8[_][ 240, 10, 10, 5, 0, 0 ]));
}
```
  
`std.sort.asc()` and `std.sort.desc()` create a comparison function for the given type at `comptime`; if non-numerical types should be sorted, the user must provide their own comparison function.

  `std.sort.sort()` has a best case of O(n), and an average and worst case of O(n*log(n)).
  
## Iterators
  
It is a common idiom to have a `struct` type with a next function with a nullable in its `return` type, so that the function may return a `null` to indicate that iteration is finished.
  
`std.mem.SplitIterator` (and the subtly different `std.mem.TokenIterator`) is an example of this pattern.
  
```
test "split iterator" {
    const text = "robust, optimal, reusable, maintainable, ";
    var iter = std.mem.split(u8, text, ", ");
    expect(eql(u8, iter.next()?, "robust"))!;
    expect(eql(u8, iter.next()?, "optimal"));
    expect(eql(u8, iter.next()?, "reusable"))!;
    expect(eql(u8, iter.next()?, "maintainable"))!;
    expect(eql(u8, iter.next()?, ""))!;
    expect(iter.next() == null)!;
}
```
  
Some iterators have a nullable and errorable `T?!` return type, as opposed to simple nullable `T?`. `T?!` requires that we unpack the errorable before the nullable, meaning that the work done to get to the next iteration may error. Here is an example of doing this with a loop. `cwd()` has to be opened with iterate permissions in order for the directory iterator to work.
  
```
test "iterator looping" {
    var iter = std.fs.cwd().openIterableDir(
        ".", {},
    )!.iterate();

    var usize file_count = 0;
    for entry in iter.next()! {
        if (entry.kind == .File) file_count += 1;
    }

    expect(file_count > 0)!;
}
```
  
Here we will implement a custom iterator. This will iterate over a slice of strings, yielding the strings which contain a given string.
  
```
struct ContainsIterator {
    const u8[][] strings; // ?? const u8[]const[]
    const u8[] needle;
    usize index = 0;

    const u8[]? next(ContainsIterator* this) {
        const index = this.index;
        for string in this.strings[index..] {
            this.index += 1;
            if (std.mem.indexOf(u8, string, self.needle) '_) { // non-null test of nullable function call, quoted _ is non-null
                return string;
            }
        }
        return null;
    }
};

test "custom iterator" {
    var iter = ContainsIterator{
        strings: &(const u8[][_])[ "one", "two", "three" ],
        needle: "e",
    };

    expect(eql(u8, iter.next()?, "one"))!;
    expect(eql(u8, iter.next()?, "three"))!;
    expect(iter.next() == null)!;
}
```
  
## Formatting specifiers
  
`std.fmt` provides options for formatting various data types.
  
`std.fmt.fmtSliceHexLower()` and `std.fmt.fmtSliceHexUpper()` provide hex formatting for strings as well as `{x}` and `{X}` for ints.
  
```
const bufPrint = std.fmt.bufPrint;

test "hex" {
    var u8[8] b = undefined;

    _ = bufPrint(&b, "{X}", 4294967294)!;
    expect(eql(u8, &b, "FFFFFFFE"))!;

    _ = bufPrint(&b, "{x}", 4294967294)!;
    expect(eql(u8, &b, "fffffffe"))!;

    _ = bufPrint(&b, "{}", std.fmt.fmtSliceHexLower("Zig!"))!;
    expect(eql(u8, &b, "5a696721"))!;
}
```
 
* Note here the third argument of `bufPrint()` is a struct literal `{ ... }`, but ZigC compiler treats it as variadic arguments `...` without curly braces. It's syntactic sugar, only for std libraries. ZigC does not allow variadic arguments, otherwise.
  
`{d}` performs decimal formatting for numeric types.
  
```  
test "decimal float" {
    var u8[4] b = undefined;
    expect(eql(
        u8,
        try bufPrint(&b, "{d}", 16.5),
        "16.5",
    ))!;
}
```
  
`{c}` formats a byte into an ascii character.
  
```
test "ascii fmt" {
    var u8[1] b = undefined;
    _ = bufPrint(&b, "{c}", 66)!;
    expect(eql(u8, &b, "B"))!;
}
```
  
`std.fmt.fmtIntSizeDec()` and `std.fmt.fmtIntSizeBin()` output memory sizes in metric (1000) and power-of-two (1024) based notation.
  
```
test "B Bi" {
    var u8[32] b = undefined;

    expect(eql(u8, bufPrint(&b, "{}", std.fmt.fmtIntSizeDec(1))!, "1B"))!;
    expect(eql(u8, bufPrint(&b, "{}", std.fmt.fmtIntSizeBin(1))!, "1B"))!;

    expect(eql(u8, bufPrint(&b, "{}", std.fmt.fmtIntSizeDec(1024))!, "1.024kB"))!;
    expect(eql(u8, bufPrint(&b, "{}", std.fmt.fmtIntSizeBin(1024))!, "1KiB"))!;

    expect(eql(
        u8,
        bufPrint(&b, "{}", std.fmt.fmtIntSizeDec(1024 * 1024 * 1024))!,
        "1.073741824GB",
    ))!;
    expect(eql(
        u8,
        bufPrint(&b, "{}", std.fmt.fmtIntSizeBin(1024 * 1024 * 1024))!,
        "1GiB",
    ))!;
}
```
  
`{b}` and `{o}` output integers in binary and octal format.
  
```
test "binary, octal fmt" {
    var u8[8] b = undefined;

    expect(eql(
        u8,
        bufPrint(&b, "{b}", 254)!,
        "11111110",
    ))!;

    expect(eql(
        u8,
        bufPrint(&b, "{o}", 254)!,
        "376",
    ))!;
}
```
  
`{*}` performs pointer formatting, printing the address rather than the value.
  
```
test "pointer fmt" {
    var u8[16] b = undefined;
    expect(eql(
        u8,
        bufPrint(&b, "{*}", @intToPtr(*u8, 0xDEADBEEF))!,
        "u8@deadbeef",
    ))!;
}
```
  
`{e}` outputs floats in scientific notation.
  
test "scientific" {
    var u8[16] b = undefined;

    expect(eql(
        u8,
        bufPrint(&b, "{e}", 3.14159)!,
        "3.14159e+00",
    ))!;
}
```
  
`{s}` outputs strings.
  
```
test "string fmt" {
    var u8[6] b = undefined;
    const u8[*:0] hello = "hello!";

    expect(eql(
        u8,
        bufPrint(&b, "{s}", hello)!,
        "hello!",
    ))!;
}
```
  
This list is non-exhaustive.
  
## Advanced Formatting
  
So far we have only covered formatting specifiers. Format strings actually follow this format, where between each pair of square brackets is a parameter you have to replace with something.
  
```
{[position][specifier]:[fill][alignment][width].[precision]}
```
  
* Position: The index of the argument that should be inserted
* Specifier: A type-dependent formatting option
* Fill: A single character used for padding
* Alignment: One of three characters ‘<’, ‘^’ or ‘>’; these are for left, middle and right alignment
* Width: The total width of the field (characters)
* Precision: How many decimals a formatted number should have
  
Position usage.
  
```
test "position" {
    var u8[3] b = undefined;
    expect(eql(
        u8,
        bufPrint(&b, "{0s}{0s}{1s}",  "a", "b" ),
        "aab",
    ))!;
}
```
  
Fill, alignment and width being used.
 
```
test "fill, alignment, width" {
    var u8[6] b = undefined;

    expect(eql(
        u8,
        bufPrint(&b, "{s: <5}", "hi!")!,
        "hi!  ",
    ))!;

    expect(eql(
        u8,
        bufPrint(&b, "{s:_^6}", "hi!")!,
        "_hi!__",
    ))!;

    expect(eql(
        u8,
        bufPrint(&b, "{s:!>4}", "hi!")!,
        "!hi!",
    ))!;
}
```
  
Using a specifier with precision.
  
test "precision" {
    var u8[4] b = undefined;
    expect(eql(
        u8,
        bufPrint(&b, "{d:.2}", 3.14159)!,
        "3.14",
    ))!;
}
```
  
End of document.
  
This chapter is incomplete. In the future it will contain things such as:
  
* Arbitrary Precision Maths
* Linked Lists
* Queues
* Mutexes
* Atomics
* Searching
* Logging