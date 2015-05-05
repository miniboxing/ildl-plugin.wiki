The `ildl` plugin for Scala allows programmers to define custom, domain-specific transformations for their libraries. In turn, these transformations allow the compiler to better optimize programs, resulting in faster execution and lower memory footprint. 

Using `ildl`, we were able to optimize [the way data is encoded and manipulated](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Data-Representation) in our programs, to [improve the way collections store their elements](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Container-Replacement), to [perform deforestation](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Deforestation) and to [optimize arrays of structs](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Array-of-Struct). Overall, these transformations produced speedups between **`1.8x`** and **`13x`** on our benchmarks. 

But before we go on to the more technical [**Getting Started section**](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started), let us take a a minute to explain why we developed  the `ildl` plugin: To express **custom**, **high-level** and **data-centric** transformations and allow programmers to apply the local **scopes**. What's that? Let's see.

## Motivation

Let's start from the beginning:

**Abstraction** is a programmer's best friend. When we think about an `Actor` we don't think about the exact machine it is running on, the network topology or what protocols are used to communicate to that actor. Instead, we see it as an entity that can send and receive messages, wherever it is. Similarly, when we think about a `Matrix`, we don't think whether it's dense or sparse, whether it's stored in a row- or column-major format or how the standard operations are implemented. Instead, we focus on the algorithm we're implementing using actors and matrices, on the higher-level goal. 

**Domain-specific libraries** naturally answer the need for abstraction. Following the brilliant [Growing a Language presentation by Guy Steele at OOPSLA 1997)](https://www.youtube.com/watch?v=_ahvzDzKdB0), modern languages expose a very small set of core concepts, such as values, methods and classes and allow libraries to extend the syntax to provide new domain-specific concepts, which aid the programmer in solving the specific problem. We have actor libraries, linear algebra libraries, cluster management libraries, image editing libraries and so on. 

**Overhead** is the most common problem that plagues domain-specific libraries. This occurs because, compared to low-level, hand-tuned code, the libraries have to make pessimistic assumptions about the way they are used by the outside code. While hand-optimized code makes use of both the domain-specific information (e.g. that `coll.map(f).map(g) == coll.map(f andThen g)`) and the low-level optimization opportunities, domain-specific libraries are stuck with very lousy translations: there is no means of expressing high-level optimization opportunities and low-level optimizations such as inlining and escape analysis are prevented by modularity, which dictates that code should be separately compiled and should be able to perform load-time linking.

Now it's getting warm:

In this context, **custom optimizations** are the key to matching the performance of low-level, hand-tuned programs. Enabling library developers to express the high-level optimization opportunities in their library  allows compilers to make use of these rules to improve performance and, in some cases, even pave the way for  other lower-level optimizations. While some argue that classical low-level optimizations such as inlining, loop un-switching and escape analysis can recover the high-level optimizations, this is rarely the case: they are prevented by modularity and the approximations in program analysis.

Expressing custom optimizations should be done in a **high-level** and **data-centric** manner. The expressive power of AST manipulations makes it very difficult to preserve the original program semantics, as semantic invariants can easily be broken without realizing it. Instead, allowing the programmers to express the transformations in the host language, through conversion methods, splits the burden of program transformation: the programmer is only responsible for the core transformation, while the compiler is responsible for applying it correctly to the program.

Finally, **scopes** allow speculation. While some transformations may be applied globally, as they can handle all possible code patterns, another category of optimizations is based on speculation: while `Vector` can both append and prepend, knowing no prepend operation will occur in a scope allows us to represent it as a simpler `ArrayBuffer` class, greatly improving the performance of random indexed access. Yet, such a speculation, that some operations will never be used, can only occur for scopes of code, not everywhere in the program.

So, to summarize, **domain-specific** libraries promote **abstraction** at the cost of additional **overhead**. However, using **custom**, **high-level** and **data-centric** transformations, applied to local **scopes**, we can recover the performance gap and reap both the benefits of productivity and execution performance.

In the [**next section**](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started) we will look at a concrete example: the Gaussian Integer encoding. 

### From here:
 * **continue reading the [Getting Started page](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started)**, where we show an example that could use the `ildl-plugin`;
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki).