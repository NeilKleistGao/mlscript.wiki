
# Review of related work

## Squid
### Statically-Typed Code Manipulation with Analytic Quasiquotes
#### Gaps
Analytic quasiquotes(Lisp): inspect the code but not safe

Statically-Typed Quasiquotes(MetaML): safe but can not inspect code

Other problems in Scala Reflection Quasiquotes:
- Lack of hygiene
- No propagation of internal typing: information will be erased after transformed
- Lack of normalization of syntactic details

#### Contributions
- Combine analytic quasiquotes and statically-typed quasiquotes: allow code inspection, and also type safe
- Scope safe and hygiene(not fully)
- `rewrite`: apply a code transformation to each sub-terms
- Types carried by manipulation functions

### Improved Safety and Expressivity for Analytic Metaprogramming
#### Gaps
Several problems in Squid:
- Not all evaluated code is well-scoped
- Higher-order patterns variables prevent code inspection: can not inspect a function body because it is strictly-lexically scoped

#### Contributions
Multi-stage calculus $\lambda^{\{\}}$:
- Prepend a '?' to the names of these free variables
- Add context requirements into the `Code` type(i.e., the names and types of free variables).
  - Allow to inspect code freely(e.g., can inspect a function body without dummy variable)\
  - When there is any context requirement, reject the interpretation/compilation

### Hygienic Scope Polymorphism
#### Gaps
Hygiene in this chapter: the absence of shadowing between identifiers in the generated programs.
The calculus $\lambda^{\{\}}$ lacks this property in scope-polymorphic functions:
```scala
def optimize[T, C](pgrm: Code[T, C]): Code[T, C] = pgrm rewrite ...
```

We don't know if the generated code can shadow variables in `C`.

The context disjointness is too restrictive and limits scope-polymorphic functions.

#### Contributions
Multi-stage calculus $\lambda^{[\alpha]}$:
- Use a first-class representation of bindings.
- The calculus is sound, scope-safe and hygienic in scope-polymorphic functions.


### Multi-Stage Programming in the Large with Staged Classes
#### Gaps
The MSP is limited to generating expressions,
and has lacked principled facilities for generating modular programs and data structures.

#### Contributions
Staged Classes:
- Enable the manipulation of OOP class definitions
- Generated code is well-typed and well-scoped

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

### Functional collection programming with semi-ring dictionaries
https://dl.acm.org/doi/abs/10.1145/3527333

#### Gaps
Some data analysis research requires to use multiple languages to perform integrative tasks, 
including SQL-flavoured query languages and machine learning frameworks.
This is difficult for an analyst and can lead to performance costs.

Existing LA/DB hybrid languages are declarative and can not be used as an IR, 
and do not support nested data.

#### Contributions
SDQL:
- Introduce semi-ring dictionaries. Based on semi-ring dictionaries, 
SDQL can be used as an IR for data analysis.
- Tighter integration of data science pipelines, good for LA/DB hybrid workloads.
- Easier for loop optimizations.
- Prove the type safety and correctness of optimizations.

#### Notes
- SDQL is already statically typed.
- It reminds me of [another LA language paper](https://drops.dagstuhl.de/opus/volltexte/2019/10817/pdf/LIPIcs-ECOOP-2019-25.pdf).
- It has some optimizations for nested dictionaries. But they are specified for SQL-like operations(e.g., join, aggregate).

### Indexed Streams: A Formal Intermediate Representation for Fused Contraction Programs
https://dl.acm.org/doi/pdf/10.1145/3591268

#### Gaps
- Prior compilers that generate fused code are complex and difficult to reason about.
- The mathematical model(i.e., the K-Relation model) does not directly provide the means for efficient computation.

#### Contributions
Indexed Streams:
- It hides details of fusion and sparse data structures beneath a high-level expression language.
  - An automata that can represent arrays and loops.
  - Translate K-Relation language into Indexed Streams so that it is easier to apply loop fusion and 
  hierachical iteration ordering, and it also helps to hide dense/sparse data representation details.

#### Notes
- Check the K-Relation paper if necessary.
- Another semi-ring-based model. Maybe we can choose one from semi-ring dictionaries and indexed streams.

### Efficient Query Processing in Python Using Compilation
https://dl.acm.org/doi/abs/10.1145/3555041.3589735

#### Gaps
Existing query optimizations are not well integrated in Python.

#### Contributions
An embedded framework for query in Python:
- Integrate optimizations into Python
- A pipeline: SQL -> Pandas -> SDQL -> C++
  - A data scientist can still benefit from the debugging facilities and portability of Python
  - Code can be optimized, thus having performance improvement

#### Notes

### Building a Compiled Query Engine in Python
https://dl.acm.org/doi/abs/10.1145/3578360.3580264

#### Gaps
- Python is good for debugging, but the performance is poor.
- Interoperation between Python and low-level code(i.e., C/C++ code) 
can not benefit from global optimizations.
- SQL has no debugging/prototype developping abilities.
- Current compilation frameworks don't focus on data query, or don't support all queries.

#### Contributions
`SDQL.py`:
- Based on semi-ring dictionaries and have good performance.
- Embedded in Python so benefit from other Python advantages.
- Support all essential query operators

#### Notes
- This paper basically is just an application of SDQL.
- Even though Python is dynamically typed, the framework still has type inference for SDQL.
- Optimizations are general data structure specializations and parallelization. Not so Interesting.

### Deep Fusion for Efficient Nested Recursive Computations
https://dl.acm.org/doi/abs/10.1145/3564719.3568698

#### Gaps
Both vertical and horizontal fusion do not consider the case of intermediate 
collections created in nested recursive computations(at different level of recursion).

#### Contributions
Deep fusion:
- Improve the performance of nested recursive functions
over a large class of collections.

#### Notes
- Three-level design:
  - DPS(Destination-Passing Style) translation
  - Coarse-Grained Deep Fusion: It removes the destination variables in the nested loops
  - Fine-Grained Deep Fusion: It removes empty intermediate collections.
- Good for nested data processing(e.g., JSON)
