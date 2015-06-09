*If you haven't read the [introductory tutorial](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-~-Introduction) already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

The benchmark files described in the reminder of this presentation are available in the [`ildl-plugin` repository](https://github.com/miniboxing/ildl-plugin/), in the [`tests/benchmarks/src/ildl/benchmark/gcd` directory](https://github.com/miniboxing/ildl-plugin/tree/master/tests/benchmarks/src/ildl/benchmark/gcd).

## Problem

The current benchmark is the Gaussian integer greatest common divisor, which is explained on [http://math.stackexchange.com/questions/82350/gcd-of-gaussian-integers](http://math.stackexchange.com/questions/82350/gcd-of-gaussian-integers).

Complex numbers with integers as both their real and imaginary parts are known as Gaussian integers, and are a countable subset of all complex numbers. The operations defined on Gaussian integers are similar to complex number operations, with one exception: division is not precise, as it rounds the result to the nearest Gaussian integer, meaning that both the real and imaginary axes will contain integers. If we run this algorithm without any compiler and virtual machine optimizations, for ```n1=544+185i``` and ```n2=131+181i```  each GCD operation takes around 130 microseconds. How can we improve the memory footprint and the performance of our code by changing the layout representations of our data types without altering the source code?

```scala
def gcd_direct(n1: (Int, Int), n2: (Int, Int)): (Int, Int) = {
  @annotation.tailrec
  def gcd_inner(n1: (Int, Int), n2: (Int, Int)): (Int, Int) = {
    val remainder = n1 % n2
    if (remainder.norm == 0) n2 else gcd_inner(n2, remainder)
  }
  if (n1.norm >= n2.norm)
    gcd_inner(n1, n2)
  else
    gcd_inner(n2, n1)
}
```

## Solution

Several factors influence the overall speedup that we wish to obtain. In the following diagram, we added intermediate steps to the transformation, in order to isolate the individual factors influencing the overall speedup.

The diagram follows the transformation of the main data type in the program: the pair of integers. The top part explains the transformation, the middle shows the updated types and the bottom part shows the exact transformation description objects used for the adrt scopes:

```
       +--- class specialization: the tuple class is already specialized in the Scala backend,
        |                          so the two integers are stored in the unboxed format. However,
        |                          a limitation in the Scala specialization (fixed by the
        |                          miniboxing transformation) dictates that even the specialized
        |                          class has a pair of generic fields. By adding our
        |                          hand-specialized alternative to tuples, we eliminate those
        |                          fields, saving on the heap memory footprint and thus on the
        |                          GC cycles.
        |
        |                  +--> encoding: instead of having a class with two fields we have the
        |                  |              java.lang.Long which encodes the two fields in one. We
        |                  |              expect to get a small performance hit, as the real and
        |                  |              imaginary components have to be encoded.
        |                  |
        |                  |                   +--> unboxing: we need to convert j.l.Long to
        |                  |                   |              scala.Long and the backend unboxes it
        |                  |                   |              without our intervention.
        |                  |                   |
(3, 4) ===> Complex(3, 4) ===> java.lang.Long ===> scala.Long (compiled to Java's unboxed long)
   \             ^                    ^                ^
    \___________/                    /                /
     \ step1.IntPairAsGaussianInt.../                /
      \                            /                /
       \                          /                /
        \________________________/                /
         \ step2.IntPairAsGaussianInteger        /
          \                                     /
           \                                   /
            \_________________________________/
              step3.IntPairAsGaussianInteger
```

### Automating the Solution

### Description Object
### Transformed Code

## Benchmark
```
+--------------------------------------------+--------------+---------+
| Benchmark                                  | Running Time | Speedup |
+--------------------------------------------+--------------+---------|
| 10000 GCD runs, original code              |      28.1 ms |    none |
| 10000 GCD runs, step 1 transformation      |      12.5 ms |    2.2x |
| 10000 GCD runs, step 2 transformation      |      15.0 ms |    1.9x |
| 10000 GCD runs, step 3 transformation      |       2.2 ms |   12.7x |
+--------------------------------------------+--------------+---------+
```
Conclusion: the speedups observed range between **`3.2x`** and **`13.6x`**.