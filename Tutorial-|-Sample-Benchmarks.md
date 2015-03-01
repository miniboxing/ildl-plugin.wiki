## GCD benchmark

### The Problem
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

### Solution
In this algorithm if we encode the Gaussian integers into 64-bit long integers, we
improve the time by a factor of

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

### Benchmark Results

## Hamming benchmark
> Code and description taken from rosettacode.org

Hamming numbers are numbers of the form 

![](http://rosettacode.org/mw/images/math/2/7/c/27c40c22beaf5d82e9aabf41eb7d92a2.png)

### The Problem
```scala
class HammingDirect extends Iterator[BigInt] {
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
  q2 enqueue 1
  q3 enqueue 1
  q5 enqueue 1
}
```

### Solution



```scala
class FunnyQueue {
  private[this] final val MAX = 20000
  private[this] val array = new Array[Long](MAX)
  private[this] var index_start = 0
  private[this] var index_stop = 0

  def enqueue(l: Long) = {
    array(index_stop) = l
    index_stop = (index_stop + 1) % 20000
  }

  def dequeue(): Long = {
    val res = array(index_start)
    index_start = (index_start + 1) % 20000
    res
  }

  def head(): Long =
    array(index_start)
}
```

### Automating the Solution

For the Hamming numbers benchmark, we took the algorithm from the Rosetta Code site and manually replaced all references to ```BigInt``` by ```Long```. Additionally, we used the ADRT transformation to replace the mutable ```Queue[Long]``` by a very simple circular buffer implemented using an array and two indices. The transformation is clearly incorrect in the general case, since converting mutable containers breaks aliasing and, furthermore, since in our very naive implementation, we throw an exception if the buffer overflows. Yet, the aggressive assumptions about the code, backed by exceptions that prevent incorrect behavior from passing unnoticed, allow us to improve the performance by a factor of 4x.

```scala
object QueueOfBigIngAsFunnyQueue extends RigidTransformationDescription {

  type High = Queue[BigInt]
  type Repr = FunnyQueue

  def toRepr(in: Queue[BigInt]): FunnyQueue @high = {
    assert(in.isEmpty, "Cannot start from a non-empty queue!")
    new FunnyQueue
  }

  def fromRepr(q: FunnyQueue @high): Queue[BigInt] = {
    assert(false, "We shouldn't need this!")
    ???
  }

  def extension_enqueue(q: FunnyQueue @high)(bi: BigInt*): Unit = {
    // we don't support more than one element :)
    assert(bi.size == 1)
    q.enqueue(bi.apply(0).toLong)
  }

  def extension_dequeue(q: FunnyQueue @high): BigInt = q.dequeue()
  def extension_head(q: FunnyQueue @high): BigInt = q.head()
}
```

```scala
adrt(QueueOfBigIngAsFunnyQueue) {
  class HammingADRT extends Iterator[BigInt] {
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
    q2 enqueue 1
    q3 enqueue 1
    q5 enqueue 1
  }
}
```

### Benchmark Results

## Retrofitting Specialization to Functions 
> As part of Miniboxing, the layout of functions is transformed with the ```ildl-plugin``` and we investigate how much a library that makes heavy use of continuation-passing style composition benefits in performance.

### The Problem
### Solution
### Automating the Solution
### Benchmark Results
