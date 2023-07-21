
# Review of related work

## Squid

TODO

## Terra
### Terra: A Multi-Stage Language for High-Performance Computing
https://dl.acm.org/doi/10.1145/2491956.2462166

#### Gaps
High-performance applications rely on generating programming techniques.
But existing methods use multiple languages and separate code generation from execution.
It is difficult to feed runtime statistics back to the compiler to perform problem-specific optimizations
and reuse existing libraries.

#### Contributions
High-level language Lua + low-level language Terra:
- Generate high-performance code dynamically, which allows using runtime feedback for optimizations
- Stage the low-level language using the high-level one
- Shared lexical scoping, separate evaluation and type reflection
- Easy to re-use high-performance libraries written in C

#### Notes
- No proof for the Terra core language
- Why the high-level language is imperative but the low-level language is purely functional...
- Lua is a dynamic-type language, which is not safe enough

### First-class runtime generation of high-performance types using exotypes
https://dl.acm.org/doi/10.1145/2594291.2594307

#### Gaps
Goal: define objects(behaviours and in-memory representations) dynamically.
But it results in performance losses.
Previous works are applied ahead-of-time and do not allow programmers to describe their own low-level implementation of types.

#### Contributions
exotypes:
- Combine meta-object protocol with multi-stage programming, using MOP to generate optimized
behaviours and in-memory representations before any instances of the object are used
- Type constructors can be composed

#### Notes
- Still lack static type checking in Lua
- Optimizations across objects require rewrite-based systems

## Work by Amir S.

To look into, and see how we would incorporate this in MLscript with static types:
 - [Functional collection programming with semi-ring dictionaries](https://dl.acm.org/doi/abs/10.1145/3527333) or perhaps this is a better alternative that produces fused code directly: [Indexed Streams: A Formal Intermediate Representation for Fused Contraction Programs](https://dl.acm.org/doi/pdf/10.1145/3591268)
 - [Efficient Query Processing in Python Using Compilation](https://dl.acm.org/doi/abs/10.1145/3555041.3589735)
 - [Building a Compiled Query Engine in Python](https://dl.acm.org/doi/abs/10.1145/3578360.3580264)
 - [Deep Fusion for Efficient Nested Recursive Computations](https://dl.acm.org/doi/abs/10.1145/3564719.3568698)


