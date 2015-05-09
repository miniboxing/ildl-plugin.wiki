<img src="images/work.png" alt="Frog Work Ahead">

**Come back soon for the final page.**

*This is a very high-level document explaining why we need the `ildl` transformation and where it fits into the universe of programming languages and execution platforms.*

**Abstraction** drove many of the breakthroughs in programming techniques:
 * Fortran and C used variables to abstract over stack slots and processor registers;
 * Smalltalk made the object-oriented approach to code evolution easy to use;
 * Haskell pioneered Parametric polymorphism and Generics, which allowed abstracting not only over values, but also over types;
 * Erlang spurred the reactive programming paradigm by including message-passing as a first-class language feature, a feature adopted in many other languages today (see the [ReactiveX platform](http://reactivex.io/));
 * ["Growing a Language" (Guy Steele, OOPSLA '97 keynote)](https://www.youtube.com/watch?v=_ahvzDzKdB0) spurred the development of small languages with flexible syntax, allowing libraries to inject new concepts which feel like first-class language features. This prompted the development of domain-specific libraries, which minimize the difference between what programmers think and what they write (compare `m1 * m2` for the matrix multiplication to 3 nested for loops).

**Overhead** is the biggest problem that plagues abstraction. Each abstraction layer has to make pessimistic assumptions about the layers above and below, sacrificing performance along the way. And, at each level of abstraction, we have come up with specific solutions that optimize the execution:

| Abstraction               | Corresponding Optimizer                        |
|---------------------------|------------------------------------------------|
| variables                 | low-level optimizers                           |
| object-orientation        | profiling interpreters, JIT compilers, tracers |
| generics                  | compiler specialization, value class support   |
| domain-specific libraries | ???                                            |

Except for **domain-specific libraries**. To see why, let us take an example of a common library for data manipulation, the collections library in Scala. The following code prints the prime numbers up to `N` with a fixed sum of their digits (for example `13` has sum of digits `4 = 1 + 3`). In Scala, we can write it as:

```scala
def printPrimesUpToNwithSumOfDigits(N: Int, sod: Int) = {
  val numbersUpToN = Vector(2 to N)
  val primesUpToN = numbersUpToN.map(isPrime(_))
  val primesUpToNwithSoD = primesUpToN.filter(sumOfDigits(_) == sod)
  primesUpToNwithSoD.foreach(println(_))
}
```

There is no reason to create the intermediate `primes*` vectors, as their elements are immediately consumed by the next operation. In practice, this operation is called deforestation or fusion. Performing deforestation is a difficult task, as the functions passed to `map` and `filter` have to be pure, otherwise their side effects can be reordered and even duplicated. 

The fundamental approaches takes so far are:
 * aggressive inlining and analysis in the compiler backend (and/or) JIT compiler: the effect analyses become overwhelmingly complex even for the simple mapping and filtering operations of the Radix-balanced Vector;
 * restricting the language to be pure (Haskell, Clojure), allowing the lazyfication of collection operations at the expense of expressive power (some may argue against this, but some patters are no longer allowed)
 * metaprogramming

Yet, unless the language is pure (Haskell, Clojure), this operation cannot be done automatically, since it could reorder and duplicate the side effects performed by the function. And, at the moment, we do not have a good solution for purity analysis. Therefore, collections take one of the two approaches:
 * perform deforestation, despite the risks (Java collections)
 * keep the eager semantics, producing redundant collections at each step (Scala collections)
```

Now it's getting warm:

In this context, **custom optimizations** are the key to matching the performance of low-level, hand-tuned programs. Enabling library developers to express the high-level optimization opportunities in their library  allows compilers to make use of these rules to improve performance and, in some cases, even pave the way for  other lower-level optimizations. While some argue that classical low-level optimizations such as inlining, loop un-switching and escape analysis can recover the high-level optimizations, this is rarely the case: they are prevented by modularity and the approximations in program analysis.

Expressing custom optimizations should be done in a **high-level** and **data-centric** manner. The expressive power of AST manipulations makes it very difficult to preserve the original program semantics, as semantic invariants can easily be broken without realizing it. Instead, allowing the programmers to express the transformations in the host language, through conversion methods, splits the burden of program transformation: the programmer is only responsible for the core transformation, while the compiler is responsible for applying it correctly to the program.

Finally, **scopes** allow speculation. While some transformations may be applied globally, as they can handle all possible code patterns, another category of optimizations is based on speculation: while `Vector` can both append and prepend, knowing no prepend operation will occur in a scope allows us to represent it as a simpler `ArrayBuffer` class, greatly improving the performance of random indexed access. Yet, such a speculation, that some operations will never be used, can only occur for scopes of code, not everywhere in the program.

So, to summarize, **domain-specific** libraries promote **abstraction** at the cost of additional **overhead**. However, using **custom**, **high-level** and **data-centric** transformations, applied to local **scopes**, we can recover the performance gap and reap both the benefits of productivity and execution performance.
