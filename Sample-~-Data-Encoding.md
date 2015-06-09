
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
Several factors influence the overall speedup. In the following diagram, we added intermediate steps to the transformation, in order to isolate the individual factors influencing the overall speedup.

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
For the Gaussian integer benchmark, we replaced the pair-based Gaussian integer representation by a long integer. Furthermore, we encoded all the operations, such as ```+```, ```-```, ```/```, ```%``` as extension methods. 

```scala
object IntPairAsGaussianInteger extends RigidTransformationDescription {
  type High = (Int, Int)
  type Repr = Long

  private def pack(re: Int, im: Int) = (re.toLong << 32l) | (im.toLong & 0xFFFFFFFFl)

  def toRepr(pair: (Int, Int)): Long @high = pack(pair._1, pair._2)
  def fromRepr(l: Long @high): (Int, Int) = (re(l), im(l))

  // interface: (no need to expose everything)
  def implicit_IntPairAsGaussianIntegerImplicit_%(n1: Long @high, n2: Long @high): Long @high = %(n1, n2)
  def implicit_IntPairAsGaussianIntegerImplicit_norm(n: Long @high): Int = norm(n)

  // implementation:
  private def re(l: Long @high): Int = (l >>> 32).toInt
  private def im(l: Long @high): Int = (l & 0xFFFFFFFF).toInt
  private def norm(l: Long @high): Int = re(l)^2 + im(l)^2
  private def c(l: Long @high): Long @high = pack(re(l), -im(l))
  private def +(n1: Long @high, n2: Long @high): Long @high = pack(re(n1) + re(n2), im(n1) + im(n2))
  private def -(n1: Long @high, n2: Long @high): Long @high = pack(re(n1) - re(n2), im(n1) - im(n2))
  private def *(n1: Long @high, n2: Long @high): Long @high = pack(re(n1) * re(n2) - im(n1) * im(n2), re(n1) * im(n2) + im(n1) * re(n2))
  private def *(n1: Long @high, n2: Int): Long @high = pack(re(n1) * n2, im(n1) * n2)
  private def /(n1: Long @high, n2: Long @high): Long @high = {
    val denom = *(n2, c(n2))
    val numer = *(n1, c(n2))
    assert(im(denom) == 0)
    pack(math.round(re(numer).toFloat / re(denom)), math.round(im(numer).toFloat / re(denom)))
  }
  private def %(n1: Long @high, n2: Long @high): Long @high = pos(IntPairAsGaussianInteger.-(n1,*(/(n1, n2), n2)))
  private def pos(n1: Long @high): Long @high = if (re(n1) < 0) pack(-re(n1), -im(n1)) else n1
  private def bits(n1: Long @high): String = f"$n1%016x"
}
```

```scala
adrt(IntPairAsGaussianInteger) {
  // inner loop:
  def gcd_adrt(n1: (Int, Int), n2: (Int, Int)): (Int, Int) = {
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
}
```

## Benchmark

+--------------------------------------------+--------------+---------+
| Benchmark                                  | Running Time | Speedup |
+--------------------------------------------+--------------+---------|
| 10000 GCD runs, original code              |      28.1 ms |    none |
| 10000 GCD runs, step 1 transformation      |      12.5 ms |    2.2x |
| 10000 GCD runs, step 2 transformation      |      15.0 ms |    1.9x |
| 10000 GCD runs, step 3 transformation      |       2.2 ms |   12.7x |
+--------------------------------------------+--------------+---------+

Conclusion: the speedups observed range between **`3.2x`** and **`13.6x`**.