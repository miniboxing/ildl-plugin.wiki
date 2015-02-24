*If you haven't read the [Introduction](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Introduction) and [Getting Started](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started) pages already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

This page will present another one of the `adrt` use cases: *collection deforestation*. In the process, we will show how the `adrt` scope enables programmers to write transformations that match and surpass dedicated optimization tools, such as the [`scala-blitz`](https://scala-blitz.github.io/) optimizer.

The benchmark results, shown in the last section, speed up our `leastSquares` benchmark by factors ranging between **`3.4x`** and **`6x`** over the normal collections and between **`2.9x`** and **`4x`** over the dedicated `scala-blitz` collection optimizer.

## The Problem

> So, how do we obtain these speedups? 

The short answer: by eliminating intermediate collections that are produced as a result of successive comprehensions applied to a collection, an optimization called *deforestation*. Intermediate collections take time to create and are immediately discarded, leading to long garbage collection cycles.

Let us take a simple example:

```scala
scala> val list = 1 to 1E6
val list: List[Int] = ...

scala> list.map(_ + 1).map(_ * 2).sum
val res0: Int = ...
```

In the above code, the first call to `map` creates a new collection, where each element has been incremented by one. This collection is used for another call `map`, leading to the creation of the third list where each element is multiplied by 2. Already at this point, the first and second collections can be safely discarded -- and will indeed be removed from the heap through garbage collection.

Later, the call to `sum` produces a single value, summing up all the elements of the third collection and making it redundant. At this point, the code has created 2 intermediate collections which took time and memory to create and will later take time to garbage collect.

## Solution

> Can we do any better? 

The answer is a clear YES. One solution is to avoid the creation of intermediate lists by collecting all the functions that are mapped over a collection and only computing the result when necessary. In our example, a result is only necessary when calling `sum`. To do this, we create a [`LazyList` interface](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/LazyList.scala):

```scala
/**
 *  This is the lazy list we're planning to use instead of
 *  scala.collection.immutable.List[T].
 *
 *  The list can be in two states:
 *   * it's just a wrapper over a List[T], with no accumulated maps
 *   * it accumulated maps, so it's a List[T] with a function that
 *     composes the accumulated maps
 */
abstract sealed trait LazyList[T] {
  /** Map */
  def map[U, That](f: T => U): LazyList[U]

  /** Fold */
  def foldLeft[U](z: U)(f: (U, T) => U): U

  /** Length */
  def length: Int

  /** Force: get a list */
  def force: List[T]
}
```

This interface has with two possible implementations:
 * a simple wrapper over a list, which we call `LazyListWrapper` and
 * a container holding a list and the composition of the functions that have to be applied, which we call `LazyListMapper`

The `LazyListWrapper` implementation is shown below:

```scala
class LazyListWrapper[T](list: List[T]) extends LazyList[T] {

  def map[U, That](f: T => U) =
    new LazyListMapper(list, f)

  def foldLeft[U](z: U)(f: (U, T) => U): U = {
    var lst = list
    var acc  = z
    while(lst != Nil) {
      acc = f(acc, lst.head)
      lst = lst.tail
    }
    acc
  }

  def length: Int = 
    list.length // since we don't support filter yet

  def force: List[T] = list
}
```

`LazyListWrapper` is optimized to avoid the cost of applying a function, which is substantial (as the benchmarks will show). However, the `LazyListMapper` collects functions and thus is required to apply them:

```scala
class LazyListMapper[T, To](list: List[To], fs: To => T) extends LazyList[T] {

  def map[U, That](f: T => U) =
    new LazyListMapper(list, fs andThen f)

  def foldLeft[U](z: U)(f: (U, T) => U): U = {
    var lst = list
    var acc  = z
    while(lst != Nil) {
      acc = f(acc, fs(lst.head))
      lst = lst.tail
    }
    acc
  }

  def length: Int = 
    list.length // since we don't support filter yet

  def force: List[T] = list.map(fs)
}
```

With these two classes, we can now turn our example into a `LazyList`:

```scala
scala> val list = 1 to 1E6
val list: List[Int] = ...

scala> new LazyListWrapper(list).map(_ + 1).map(_ * 2).foldLeft(0)(_+_)
val res1: Int = ...
```

This avoids the creation of intermediate collections, since the two functions (`_ + 1` and `_ * 2`) are collected by the `LazyListMapper` and are only executed with the `foldLeft, bringing a 2-3x speedup compares to the earlier example. But asking the programmers to modify their code is usually not going to make them happy. So a more automated approch is required.

## Automating the Solution

> Can we automate this transformation? 

YES, using the `adrt` scope. To start, we need to define a transformation description object, which will allow jumping between `List[T]` and `LazyList[T]`.

Since the two collections are generic, we need to use a `FreestyleTransformationDescription` instead of the more common `RigidTransformationDescription`. You can read more on the [`Transformation Description` page](https://github.com/miniboxing/ildl-plugin/wiki/Details-|-Transformation-Description) about these transformations. The transformation description object we used for the benchmark is located in the [`DescrObject.scala`](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/DescrObject.scala) file.

To start, we need to specify how a list is transformed:

```scala
object ListAsLazyList extends FreestyleTransformationDescription {

  // conversions:
  def toRepr[T](list: List[T]): LazyList[T] @high = new LazyListWrapper(list)
  def fromRepr[T](lazylist: LazyList[T] @high): List[T] = lazylist.force

  // operations:
  // none yet :)
}
```

The generic `fromRepr` and `toRepr` methods allow the `adrt` scope to transform between `List[T]` and `LazyList[T]`. That is great. But there's a problem here:

```scala
scala> val list = 1 to 1E6
val list: List[Int] = ...

scala> adrt(ListAsLazyList){ list.map(_ + 1).map(_ * 2).sum }
<console>:8: warning: The method map can be optimized if you define a public, non-overloaded
and matching exension method for it in object ListAsLazyList, with the name extension_map
             adrt(ListAsLazyList){ list.map(_ + 1).map(_ * 2).sum }
                                       ^
val res2: Int = ...
```

Hmm, and if we benchmark performance, there's no improvement at all. Why could this be?

The `adrt` scope is conservative: although there is a `map` method on `LazyList`, it does not match the signature of `List[A]`'s `map`, which is:

```scala
def map[B, That](f: A => B)(implicit bf: CanBuildFrom[Repr, B, That]): That
```

Furthermore, even if the signatures would match, it wouldn't redirect a method without the transformation description object clearly specifying it. Therefore, the key is the transformation description object again:

```scala
object ListAsLazyList extends FreestyleTransformationDescription {

  // conversions:
  def toRepr[T](list: List[T]): LazyList[T] @high = new LazyListWrapper(list)
  def fromRepr[T](lazylist: LazyList[T] @high): List[T] = lazylist.force

  // operations:
  // optimizing the length:
  def extension_length[T](lazylist: LazyList[T] @high) =
    lazylist.length

  // optimizing the map method:
  def extension_map[T, U, That](lazylist: LazyList[T] @high)
                               (f: T => U)(implicit bf: CanBuildFrom[List[T], U, That]): LazyList[U] @high =
    ...

  // optimizing the foldLeft method:
  def extension_foldLeft[T, U](lazylist: LazyList[T] @high)
                              (z: U)(f: (U, T) => U): U =
    lazylist.foldLeft(z)(f)

  // optimizing the sum method:
  def extension_sum[T, U >: T](lazylist: LazyList[T] @high)
                              (implicit num: Numeric[U]): U =
    lazylist.foldLeft(num.zero)(num.plus)
}
```

The code here is describing exactly how to transform the `List[T]` operations to `LazyList[T]` operations. This is further described in the [`Transformation Description` page](https://github.com/miniboxing/ildl-plugin/wiki/Details-|-Transformation-Description). But let us focus on the content of the `extension_map` method:

```scala
  def extension_map[T, U, That](lazylist: LazyList[T] @high)
                               (f: T => U)(implicit bf: CanBuildFrom[List[T], U, That]): LazyList[U] @high = {

    // sanity check => we could accept random canBulildFrom objects,
    // but that makes the transformation slightly more complex
    assert(bf == List.ReusableCBF, "The LazyList transformation only supports " +
                                   "using the default `CanBuildFromObject`" +
                                   "from the Scala collections library.")
    lazylist.map(f)
  }
```

There are several things to see here:
1) The `map` method of `List[T]` takes more parameters than the `LazyList[T]` map, specifically the `CanBuildFrom` object
2) The `CanBuildFrom` object is matched against the standard collections object that would produce another `List[U]` -- so we cannot inject a custom `buildFrom` object
3) At the expense of the least surprise principle, we could force point 2) in the type system:

```scala
  // optimizing the map method:
  def extension_map[T, U, That](lazylist: LazyList[T] @high)
                               (f: T => U)(implicit bf: List.ReusableCBF.type): LazyList[U] @high = {
```

This would prevent other `CanBuildFrom` objects from type-checking and would therefore produce the warning we've seen before when map is invoked with a custom `CanBuildFrom` object.

Another thing we can notice lies in the definition of the `exension_foldLeft` method. This is the signature for `foldLeft` in `List[A]`:

```scala
  def foldLeft[B](z: B)(f: (B, A) => B): B = ...
```

If we look at the `extension_foldLeft` method, we can see that it has 2 type parameters:

```scala
  def extension_foldLeft[T, U](lazylist: LazyList[T] @high)
                              (z: U)(f: (U, T) => U): U =
    lazylist.foldLeft(z)(f)
```

Although the arguments must match exactly, the type parameters will be re-inferred when redirecting methods. This allows programmers to add or remove type parameters when defining the transformation description object.

## Benchmark Results

With this long introduction, we can now look at the benchmark. We tested the deforestation mechanism on the [least squares method](http://en.wikipedia.org/wiki/Least_squares) for fitting a straight line that best approximates a set of `(x, y)` points given. The benchmarked methods are located in the [`LeastSquares.scala` file](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/LeastSquares.scala) and are called using the [scalameter benchmarking framework](https://scalameter.github.io/) from [`Benchmark.scala`](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/Benchmark.scala).

Given a `List[(Double, Double)]`, we can compute the `slope` and the `offset` of a straight line that best approximates the data:

```scala
  def leastSquaresDirect(data: List[(Double, Double)]): (Double, Double) = {
    val size = data.length
    val sumx = data.map(_._1).sum
    val sumy = data.map(_._2).sum
    val sumxy = data.map(p => p._1 * p._2).sum
    val sumxx = data.map(p => p._1 * p._1).sum

    val slope  = (size * sumxy - sumx * sumy) / (size * sumxx - sumx * sumx)
    val offset = (sumy * sumxx - sumx * sumxy) / (size * sumxx - sumx * sumx)

    (slope, offset)
  }
```

The same can be done using an `adrt` scope and an `optimize` scope from [scala-blitz](https://scala-blitz.github.io/):

```scala
  adrt(ListAsLazyList){
    def leastSquaresADRT(data: List[(Double, Double)]): (Double, Double) = {
      // same code as before:
      val size = data.length
      val sumx = data.map(_._1).sum
      val sumy = data.map(_._2).sum
      val sumxy = data.map(p => p._1 * p._2).sum
      val sumxx = data.map(p => p._1 * p._1).sum

      val slope  = (size * sumxy - sumx * sumy) / (size * sumxx - sumx * sumx)
      val offset = (sumy * sumxx - sumx * sumxy) / (size * sumxx - sumx * sumx)

      (slope, offset)
    }
  }

  def leastSquaresBlitz(data: List[(Double, Double)]): (Double, Double) = optimize {
    // same code as before:
    val size = data.length
    val sumx = data.map(_._1).sum
    val sumy = data.map(_._2).sum
    val sumxy = data.map(p => p._1 * p._2).sum
    val sumxx = data.map(p => p._1 * p._1).sum

    val slope  = (size * sumxy - sumx * sumy) / (size * sumxx - sumx * sumx)
    val offset = (sumy * sumxx - sumx * sumxy) / (size * sumxx - sumx * sumx)

    (slope, offset)
  }
```

## Running the Benchmark

To run the benchmark, we invoke `sbt`:

```text
$ sbt
...
> ildl-benchmarks/run

Multiple main classes detected, select one to run:

 [1] ...
 [2] ...
 [3] ...
 [4] ...
 [5] ildl.benchmark.deforest.BenchmarkRunner

Enter number: 5

[... tons of output ...]
```

When benchmarking these methods on a `i7-4702HQ` processor with the frequency set to `2.20GHz` and with a heap of `2GB` given to the `Oracle Java Virtual Machine version 1.7.0_76`, we obtained the following numbers:

```
::Benchmark leastSquares::
cores: 8
hostname: sun-cpu
jvm-name: Java HotSpot(TM) 64-Bit Server VM
jvm-vendor: Oracle Corporation
jvm-version: 24.76-b04
os-arch: amd64
os-name: Linux
Parameters(size -> 1000000, bench -> direct): 545.601214
Parameters(size -> 1000000, bench -> adrt1_): 319.978792
Parameters(size -> 1000000, bench -> blitz_): 359.30155
Parameters(size -> 2000000, bench -> direct): 2284.408105
Parameters(size -> 2000000, bench -> adrt1_): 1452.584216
Parameters(size -> 2000000, bench -> blitz_): 1642.705187
Parameters(size -> 3000000, bench -> direct): 4133.304171
Parameters(size -> 3000000, bench -> adrt1_): 1951.562975
Parameters(size -> 3000000, bench -> blitz_): 2147.267612
Parameters(size -> 4000000, bench -> direct): 7162.877014
Parameters(size -> 4000000, bench -> adrt1_): 3023.092837
Parameters(size -> 4000000, bench -> blitz_): 5172.119516
Parameters(size -> 5000000, bench -> direct): 8025.972967
Parameters(size -> 5000000, bench -> adrt1_): 2393.293038
Parameters(size -> 5000000, bench -> blitz_): 4763.141488
```

Placed into a table, the numbers are:

| Size      | Direct (ms) |  ADRT (ms)  | Blitz (ms)  |
|-----------|------------:|------------:|------------:|
| `1M elts` |     `545.6` | **`320.0`** |     `359.3` |
| `2M elts` |    `2284.4` |**`1452.6`** |    `1642.7` |
| `3M elts` |    `4133.3` |**`1951.5`** |    `2147.2` |
| `4M elts` |    `7162.9` |**`3023.1`** |    `5172.1` |
| `5M elts` |    `8026.0` |**`2393.3`** |    `4763.1` |

The numbers show speedups ranging between **`1.7x`** and **`3.5x`** over the normal collection operations. Still, there is room for improvement.

## Adding Specialization

> During a discussion with @DarkDimius, one of the authors of `scala-blitz`, he pointed out that, for out example, `scala-blitz` only performs specialization, not deforestation. Therefore, although the `adrt` and `blitz` running times are on-par, they are obtained through very different optimizations. And he asked why is `LazyList` not specialized?

That's what we did: we prepared a [specialized version of `LazyList`, called `LazySpecializedList`](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/specialized/LazySpecializedList.scala) and another [transformation description object](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/deforest/specialized/DescrObject.scala).

> I see `@specialized`, but couldn't this be done with [`@miniboxed`](http://scala-miniboxing.org)? 

Yes, it could be done with [miniboxing](http://scala-miniboxing.org), but that would require adding another compiler plugin to the build and the phases being injected might overlap. But yes, this is indeed the case: it could be done equally well with the miniboxing plugin.

> Okay, what are the results?

We benchmarked all four transformations side by side, and this is what we got:

```
::Benchmark leastSquares::
cores: 8
hostname: sun-cpu
jvm-name: Java HotSpot(TM) 64-Bit Server VM
jvm-vendor: Oracle Corporation
jvm-version: 24.76-b04
os-arch: amd64
os-name: Linux
Parameters(size -> 1000000, bench -> direct): 545.601214
Parameters(size -> 1000000, bench -> adrt1_): 319.978792
Parameters(size -> 1000000, bench -> adrt2_): 90.266205
Parameters(size -> 1000000, bench -> blitz_): 359.30155
Parameters(size -> 2000000, bench -> direct): 2284.408105
Parameters(size -> 2000000, bench -> adrt1_): 1452.584216
Parameters(size -> 2000000, bench -> adrt2_): 658.810374
Parameters(size -> 2000000, bench -> blitz_): 1642.705187
Parameters(size -> 3000000, bench -> direct): 4133.304171
Parameters(size -> 3000000, bench -> adrt1_): 1951.562975
Parameters(size -> 3000000, bench -> adrt2_): 962.96202
Parameters(size -> 3000000, bench -> blitz_): 2147.267612
Parameters(size -> 4000000, bench -> direct): 7162.877014
Parameters(size -> 4000000, bench -> adrt1_): 3023.092837
Parameters(size -> 4000000, bench -> adrt2_): 2100.185309
Parameters(size -> 4000000, bench -> blitz_): 5172.119516
Parameters(size -> 5000000, bench -> direct): 8025.972967
Parameters(size -> 5000000, bench -> adrt1_): 2393.293038
Parameters(size -> 5000000, bench -> adrt2_): 1643.641197
Parameters(size -> 5000000, bench -> blitz_): 4763.141488
```

In the table:

|  Size      |  Direct (ms) |   ADRT1 (ms) |  ADRT2 (ms)  |  Blitz (ms)  |
|------------|-------------:|-------------:|-------------:|-------------:|
|            |              |   `generic`  |`@specialized`|              |
|  `1M elts` |      `545.6` |      `320.0` |  **`90.3`**  |      `359.3` |
|  `2M elts` |     `2284.4` |     `1452.6` | **`658.8`**  |     `1642.7` |
|  `3M elts` |     `4133.3` |     `1951.5` | **`963.0`**  |     `2147.2` |
|  `4M elts` |     `7162.9` |     `3023.1` |**`2100.2`**  |     `5172.1` |
|  `5M elts` |     `8026.0` |     `2393.3` |**`1643.6`**  |     `4763.1` |

Conclusions:
 * the `adrt` deforestation based on `LazySpecializedList` speeds up the user's code by factors between **`3.4x`** and **`6x`** compared to the direct implementation;
 * compared to the `scala-blitz` optimizer, the speedups are between **`2.9x`** and **`4x`**.


There are some observations/fine print disclaimers:

* Our simple `LazyList[T]` only handles `map`, but it could handle operations such as `filter`, `groupBy` and `foldRight` as well, since following the examples set in literature; 
* The deforestation example here should not be mistaken for fusion. In a fusion example, the five values in the least squares method (`size`, `sumx`, `sumy`, `sumxx` and `sumxy`) would all be computed in a single list traversal, making the execution much more efficient. However, since the `sum` method needs to return a value, this is currently not possible to do with the `adrt` infrastructure. The `scala-blitz` optimizer will add the fusion feature in the future;
* Numbers are jittery due to patterns in the otherwise non-deterministic Garbage Collection cycles -- some sizes cause.

### From here:
 * **to continue reading the samples and benchmarks series, jump to the [off-heap memory example](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Off-heap-Memory)**
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)
