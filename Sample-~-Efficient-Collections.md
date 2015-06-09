*If you haven't read the [introductory tutorial](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-~-Introduction) already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

The benchmark files described in the reminder of this presentation are available in the [`ildl-plugin` repository](https://github.com/miniboxing/ildl-plugin/), in the [`tests/benchmarks/src/ildl/benchmark/hamming` directory](https://github.com/miniboxing/ildl-plugin/tree/master/tests/benchmarks/src/ildl/benchmark/hamming).

## Problem
The current benchmark is finding the 10001-th Hamming number, and the implementation is lifted directly from the Rosetta code website: http://rosettacode.org/wiki/Hamming_numbers#Scala and adapted to improve performance.

## Solution

Several factors influence the overall speedup. In the following diagram, we added intermediate steps to the transformation, in order to isolate the individual factors influencing the overall speedup.

The diagram follows the transformation of the main two data types in the program: BigInt and Queue[BigInt]. The top part explains the transformation, the middle shows the updated types and the bottom part shows the exact transformation description objects used for the adrt scopes:

```
               +--> this transformation is the one that brought the most benefit, since it achieved
               |    two results at once: being implemented as a fixed-size circular buffer queue
               |    and backed by a simple array, it improved locality and reduced access time.
               |    Furthermore, the Queue.enque method takes a variable number of arguments, which
               |    adds further overhead for packing and unpacking them. Using enqueue1, we used
               |    the fact that we only introduce one element at a time to our advantage: this
               |    way, we avoid the overhead associated to the variable number arguments.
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
BigInt        ===> BigInt      ===> java.lang.Long ===> scala.Long  (compiled to Java's unboxed long)
Queue[BigInt] ===> FunnyQueue* ===> FunnyQueue*    ===> FunnyQueue* (* FunnyQueue-s are specialized
   \                  ^                  ^                  ^          by hand for the element type)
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
```


### Description Object

### Transformed Code 

## Benchmark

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