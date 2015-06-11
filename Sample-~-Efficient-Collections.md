*If you haven't read the [introductory tutorial](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-~-Introduction) already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

This section will show a benchmark we have randomly picked from the [Rosetta code](http://rosettacode.org/wiki/Rosetta_Code) repository: [The Hamming Numbers benchmark](http://rosettacode.org/wiki/Hamming_numbers#Scala). The benchmark files are available in the [`ildl-plugin` repository](https://github.com/miniboxing/ildl-plugin/), in the [`tests/benchmarks/src/ildl/benchmark/hamming` directory](https://github.com/miniboxing/ildl-plugin/tree/master/tests/benchmarks/src/ildl/benchmark/hamming). If you have an Eclipse installation, they are available under the `ildl-benchnarks` project, in the `src` directory, in package `ildl.benchmark.hamming`.

## Problem

Hamming numbers are a monotonically increasing sequence of numbers formed using just the prime factors 2, 3 and 5:
```
H(i,j,k) = 2^i + 3^j + 5^k
```
The tricky part in generating the sequence of Hamming numbers is that the three factors `i`, `j` and `k` are not monotonically increasing, not even if we sum them up. For example, `4` (which corresponds to factors `i=2`, `j=0`, `k=0`) comes before `5` (which corresponds to factors `i=0`, `j=0`, `k=1`).

## Solution

We have taken the 2nd solution on the Rosetta code website:

```scala
class Hamming extends Iterator[BigInt] {
  import scala.collection.mutable.Queue
  val q2 = new Queue[BigInt]
  val q3 = new Queue[BigInt]
  val q5 = new Queue[BigInt]
  def enqueue(n: BigInt) = {
    q2 enqueue n * 2
    q3 enqueue n * 3
    q5 enqueue n * 5
  }
  def next = {
    val n = q2.head min q3.head min q5.head
    if (q2.head == n) q2.dequeue
    if (q3.head == n) q3.dequeue
    if (q5.head == n) q5.dequeue
    enqueue(n)
    n
  }
  def hasNext = true
  List(q2, q3, q5) foreach (_ enqueue 1)
}
```

This code located in [`HammingNumbers.scala`](https://github.com/miniboxing/ildl-plugin/blob/master/tests/benchmarks/src/ildl/benchmark/hamming/HammingNumbers.scala), in four versions, corresponding to the original code followed by 3 transformed versions (which have the same code, except for the `adrt` scopes).

There is one change we made from the original benchmark: In Scala, the [`mutable.Queue`](http://www.scala-lang.org/api/current/index.html#scala.collection.mutable.Queue) only allows [queueing a batch of elements](http://www.scala-lang.org/api/current/index.html#scala.collection.mutable.Queue@enqueue%28elems:A*%29:Unit), not just one. Since we only enqueue one element at a time, we created an [implicit wrapper which adds the `enqueue1` method](https://github.com/miniboxing/ildl-plugin/blob/oopsla15/tests/benchmarks/src/ildl/benchmark/hamming/HammingNumbers.scala#L87-L89):

```scala
  // we want to be able to enqueue a single element at once -- please see the
  // comment above for the explanation of enqueue1 vs enqueue. Note that we
  // have made QueueWithEnqueue1 a value class, thus preventing the creation
  // of an object in order to perform the enqueue1 operation:
  implicit class QueueWithEnqueue1[T](val q: Queue[T]) extends AnyVal {
    def enqueue1(t: T) = q.enqueue(t)
  }
```

For the original code, the wrapper just uses the batch `enqueue` to introduce one element, but our custom ring buffer queue is able to intercept the `enqueue1` method and benefit from that.

We will now describe the optimizations that we've done on this code using `ildl` transformations.

### Description Object

Several factors influence the overall speedup. To see how each change influences the performance, we added intermediate steps to the transformation, allowing us to pinpoint exactly which transformation adds more benefit.

The follwing diagram shows the three transformation steps we implemented:

```
BigInt        ===> BigInt      ===> java.lang.Long ===> scala.Long
Queue[BigInt] ===> FunnyQueue* ===> FunnyQueue*    ===> FunnyQueue*
   \                  ^                  ^                  ^
    \________________/                  /                  /
     \ step1.QueueOfLongAsFunnyQueue   /                  /
      \                               /                  /
       \                             /                  /
        \___________________________/                  /
         \ step2.BigIntAsLong +                       /
          \ step2.QueueOfLongAsFunnyQueue            /
           \                                        /
            \______________________________________/
              step3.BigIntAsLong +
               step3.QueueOfLongAsFunnyQueue

* FunnyQueue-s are specialized by hand for the element type
```

We will now describe each step individually.

#### Step1. The Circular Buffer, called FunnyQueue

Transforming the queue into a circular array-based buffer brought the most benefit, since it achieved
two results at once: being implemented as a fixed-size circular buffer queue and backed by a simple array, it improved locality and reduced access time. 

Furthermore, as shown before, `Queue.enque` takes a batch of elements, which adds further overhead for packing and unpacking them. By intercepting `enqueue1` allowed us to specialize the case where we introduce only one element at a time, bringing an overall speedup of 2.4x to the benchmark.

The `FunnyQueue` code is:

```scala
/** An array-based ring buffer used as a queue.
 *  This is the version that stores BigInts. */
class FunnyQueue {

  private[this] final val MAX = 6000
  private[this] val array = new Array[BigInt](MAX)
  private[this] var index_start = 0
  private[this] var index_stop = 0

  def enqueue(l: BigInt): Unit = {
    array(index_stop) = l
    index_stop = (index_stop + 1) % MAX
  }

  def dequeue(): BigInt = {
    val res = array(index_start)
    index_start = (index_start + 1) % MAX
    res
  }

  def head(): BigInt =
    array(index_start)
}
```

The code is located in [`FunnyQueue.scala`](https://github.com/miniboxing/ildl-plugin/blob/oopsla15/tests/benchmarks/src/ildl/benchmark/hamming/step1/FunnyQueue.scala) files attached to each step. Also note that the `FunnyQueue` implementation is specialized by hand to the type we're expecting to use.

Since in the first step we're only changing the `Queue` implementation, the 


```
               |
               |                +--> knowing the range is limited, we can reduce the size of the
               |                |    data by switching from the scala.BigInt object (backed by
               |                |    the java.math.BigInteger) to a smaller java.lang.Long. This
               |                |    saves some memory and some cycles when operating on the data,
               |                |    although there's not a lot of saving since both BigInt and
               |                |    java.lang.Long are heap-allocated objects.
               |                |
               |                |                   +--> unboxing: we switch from j.l.Long to
               |                |                   |              scala.Long and the backend
               |                |                   |              automatically unboxes it in
               |                |                   |              method signatures and the
               |                |                   |              underlying array used by the
               |                |                   |              FunnyQueue data structure.
               |                |                   |


### Transformed Code 

## Benchmark
The current benchmark is finding the 10001-th Hamming number, and the implementation is lifted directly from the Rosetta code website: http://rosettacode.org/wiki/Hamming_numbers#Scala and adapted to improve performance.

```
+------------------------------------+--------------+---------+
| Benchmark                          | Running Time | Speedup |
+------------------------------------+--------------+---------|
| 10001-th Hamming number, original  |      6.56 ms |    none |
| 10001-th Hamming number, step1     |      2.70 ms |    2.4x |
| 10001-th Hamming number, step2     |      2.16 ms |    3.0x |
| 10001-th Hamming number, step3     |      1.64 ms |    4.0x |
+------------------------------------+--------------+---------+
```
Conclusion: Using the nested ADRT scopes allows the code to run between **`1.79x`** and **`3x`** faster.