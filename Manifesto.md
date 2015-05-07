*This is a very high-level document explaining why we need the `ildl` transformation and where it fits into the universe of programming languages and execution platforms.*

**Abstraction** drove many of the breakthroughs in programming languages were related to abstraction:
 * Fortran and C used variables to abstract over stack slots and processor registers
 * Smalltalk and later Java became know for the object-oriented approach to code evolution
 * Erlang included message-passing as a first-class language citizen, spurring a new direction in programming
 * "Building a language"

When we think about an `Actor` we don't think about the exact machine it is running on, the network topology or what protocols are used to communicate to that actor. Instead, we see it as an entity that can send and receive messages, wherever it is. Similarly, when we think about a `Matrix`, we don't think whether it's dense or sparse, whether it's stored in a row- or column-major format or how the standard operations are implemented. Instead, we focus on the algorithm we're implementing using actors and matrices, on the higher-level goal. 

Here, we're paying the cost of abstraction. 

**Domain-specific libraries** naturally answer the need for abstraction. Following the brilliant [Growing a Language presentation by Guy Steele at OOPSLA 1997)](https://www.youtube.com/watch?v=_ahvzDzKdB0), modern languages expose a very small set of core concepts, such as values, methods and classes and allow libraries to extend the syntax to provide new domain-specific concepts, which aid the programmer in solving the specific problem. We have actor libraries, linear algebra libraries, cluster management libraries, image editing libraries and so on. 

**Overhead** is the most common problem that plagues domain-specific libraries. This occurs because, compared to low-level, hand-tuned code, the libraries have to make pessimistic assumptions about the way they are used by the outside code. While hand-optimized code makes use of both the domain-specific information (e.g. that `coll.map(f).map(g) == coll.map(f andThen g)`) and the low-level optimization opportunities, domain-specific libraries are stuck with very lousy translations: there is no means of expressing high-level optimization opportunities and low-level optimizations such as inlining and escape analysis are prevented by modularity, which dictates that code should be separately compiled and should be able to perform load-time linking.

Now it's getting warm:

In this context, **custom optimizations** are the key to matching the performance of low-level, hand-tuned programs. Enabling library developers to express the high-level optimization opportunities in their library  allows compilers to make use of these rules to improve performance and, in some cases, even pave the way for  other lower-level optimizations. While some argue that classical low-level optimizations such as inlining, loop un-switching and escape analysis can recover the high-level optimizations, this is rarely the case: they are prevented by modularity and the approximations in program analysis.

Expressing custom optimizations should be done in a **high-level** and **data-centric** manner. The expressive power of AST manipulations makes it very difficult to preserve the original program semantics, as semantic invariants can easily be broken without realizing it. Instead, allowing the programmers to express the transformations in the host language, through conversion methods, splits the burden of program transformation: the programmer is only responsible for the core transformation, while the compiler is responsible for applying it correctly to the program.

Finally, **scopes** allow speculation. While some transformations may be applied globally, as they can handle all possible code patterns, another category of optimizations is based on speculation: while `Vector` can both append and prepend, knowing no prepend operation will occur in a scope allows us to represent it as a simpler `ArrayBuffer` class, greatly improving the performance of random indexed access. Yet, such a speculation, that some operations will never be used, can only occur for scopes of code, not everywhere in the program.

So, to summarize, **domain-specific** libraries promote **abstraction** at the cost of additional **overhead**. However, using **custom**, **high-level** and **data-centric** transformations, applied to local **scopes**, we can recover the performance gap and reap both the benefits of productivity and execution performance.
