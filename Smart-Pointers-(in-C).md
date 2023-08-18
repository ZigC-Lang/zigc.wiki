# Smart Pointers (in C)

## Possible succinct Syntax

```c
byte x = 3;
byte b = undefined;
byte* p = &x; b = *p; // Box<>/unique_ptr<>, auto free() at block-end
byte# ps = &x; b = *ps; // Rc<>/shared_ptr<>, reference --count at block-end, auto free() at ref_count==0
byte@ pw = ps; b = *ps; // weak_ptr<>, referring shared_ptr<>, no reference count, temporal ptr or evading cyclic reference 
byte& rb = x; b = rb; // reference
byte$ pb = &x; b = *pb; // (?)
byte% pb = &x; b = *pb; // (?)
byte^ pb = &x; b = *pb; // (?)
```
  
## Reference Implementation
  
### Smart Pointers in C

* https://github.com/psevon/exceptions-and-raii-in-c.git
* https://snai.pe/posts/c-smart-pointers (blog)

### Hans Boehm's GC in C

* https://www.hboehm.info/gc