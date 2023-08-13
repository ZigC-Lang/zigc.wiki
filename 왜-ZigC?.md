# 왜 ZigC?
## Zig장점 계승
    * comptime
    * error handling
    * optional
    * C수용성([*], align(), alllowzero, @cInclude, extern "c", -lc, sentinel, cc/c++ compile option, calling convention, opaque, c_ types, packed struct, enum(c_int))
    * test
    * doc string
    * vector & SIMD
    * tuple
    * tagged union
    * defer, errdefer
    * type as value, reflection
    * arbitrary length int
    * inline loop/switch
    * result location semantics
    * exaustive switch
    * array index boundary check
  
## 신택스 개선
    * C언어(C/C++/C#/D/Dart/Obj-C/Java/PHP) 계열언어 변수/함수 선언방식으로 변경
        * C형 변수/함수 선언은 전통적이고 익숙함
        * 모두 C언어 전통에 따르기 때문에 거의 동일함
        * 꼭 그러해야 하나? 현대언어들은 대부분 파스칼형태의 타입/함수 형식을 따름  (Rust/TypeScript/Python/Swift/Kotlin/Zig/Go)
        * 파스칼형 변수/함수 선언은 좀더 명확하고 파싱에 유리
            * 단 세부 신택스가 미묘하게 다 달라 혼란스러움
  
```c
int add(int a, int b) {
  int sum = a+b;
  return sum;
}
```
```zig
fn add(a: int, b: int) int {
  var sum: int = a+b;
  return sum;
}
```
     

## 불합리해 보이는 신택스 개선
    * bizarre while/for to Go style for loop
    * try x to x!
    * x.? to x?
    * x.* to *x
    * orelse to catch(null)
    * , to ; in union/struct

## 응용개발에 불필요한 디테일 제거 또는 단순화
    * 불필요해보이는 것들
        * noreturn, unreachable, opaque
        * anytype, anyopaque, anyframe
    * 로우레벨 디테일 하이딩
        * align(), allowzero, [*], sentinel

## 추가가 필요한 feature / Zig++
    * native string, map, vector
    * interface/class
    * smart pointers for garbage collection(box/rc), ownership(unique/shared)
    * goroutine & channel

## Language Positioning
    * Java: C++ replacement, Oracle
    * C#: C++ replacement, Microsoft
    * Zig: C replacement
    * Rust: Safe & Low level, C++ replacement
    * D: C++ Replacement
    * Swift: Obj-C replacement, Apple iOS
    * Kotlin: Java replacement, Android, Google
    * Scala: Java replacement with functional flavor, big data
    * Dart: Javascript replacement, Google
    * Typescript: JavaScript replacement
    * Mojo: Python replacement
    * Nim: Python style system programming
    * Odin: C++ replacement
    * Crystal: Ruby replacement

## 접근방식
    * Zig lib parser 변형 
    * PEG & Packrat?
        * https://github.com/TheLartians/PEGParser