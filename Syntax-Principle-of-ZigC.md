Syntax Principle of ZigC.md
  
# ZigC Syntax Principle
  
ZigC's primary goal is to prioritize the ergonomics of developers by providing a **simple**, elegant, intuitive, and **familiar** syntax, all built on top of the innovative language of Zig.
  
Performance, security, scalability, and adaptability are not concerns of ZigC. These aspects are delegated to the underlying language of Zig. Zig language claims to be the modern successor of the good old language of C, and ZigC starts itself from this claim.
  
The following are the principles that govern the formulation of ZigC's syntax:
  
* It should be most comfortable for C programmers.
* It should accommodate all the modern syntax introduced by Zig, but in a more C-like way.
* It should take the simplest form when compared to other modern languages.
* It should guarantee zero overhead on Zig, which also guarantees zero overhead on C.
* It may remove unnecessary details from Zig or even C, if possible.
* It may compromise rigid rules if it helps programmers' happiness.
* It may sacrifice compile time if it helps programmers' sanity.
  
## Programmer Ergonomics Matter
  
Programmers are constantly overwhelmed with information. If it is not absolutely necessary, don't force them to learn new concepts.
  
Use familiar words, leverage existing concepts, and minimize the introduction of new elements. Ideally, make things so obvious and familiar that explanations become unnecessary.
  
Use analogies and adopt similar approaches for similar things.
  
## Presentation Matters
  
Hide complex details from most programmers who won't need them.

Avoid overwhelming programmers with a massive amount of information all at once.

Define the essential parts that are sufficient for most people. Introduce additional concepts gradually by grouping them into:

* Basic Language Part: Enough to perform most programming tasks.
* Extended Syntax: Reserved for those fluent in ZigC to write more concise code.
* C Interoperability Stuff: Intended for those who need to integrate with legacy C codebases.
  
