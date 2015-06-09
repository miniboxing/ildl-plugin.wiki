<img src="http://scala-miniboxing.org/images/ildl-logo.png" alt="ildl logo" width="100" align="right">
The `ildl-plugin` is a meta-programming technique aimed at allowing safe, custom data representation transformations across library boundaries. In practice, it allows programmers to improve the performance of their code by writing transformations which store data more efficiently. Let's take an example:

--- 

The `ildl` plugin for Scala allows programmers to define custom transformations for their code. This is especially interesting for library developers, who can distribute optimizing transformations along with the library artifacts, making them readily available to programmers. In turn, the transformations allow the compiler to optimize the data encoding, storage and operations, resulting in faster executions and a lower memory footprint. On our benchmarks, `ildl` transformations induced speedups between **`1.8x`** and **`13x`**. 

The transformation mechanism provided by the `ildl` plugin is very versatile and can accommodate a wide range of use cases:

 * [[Memory-efficient data encoding|Sample-~-Data-Encoding]]
 * [[Access-efficient collections|Sample-~-Efficient-Collections]]
 * [[Optimizing the operations executed through deforestation|Sample-~-Deforestation]]
 * [[Optimizing the underlying collection storage|Sample-~-Array-of-Struct]]

Defining a transformation is as simple as defining a Scala object:

```scala
/** 
 *  Encodes pairs of integers as long integers, saving
 *  as much as 64 - 8 = 56 bytes for each pair on the
 *  standard Oracle Java Virtual Machine version 7.
 */
object IntPairAsLong extends TransformationDescription {
  def toRepr(pair: (Int, Int)): Long = ...
  def toHigh(long: Long): (Int, Int) = ...
}
```

And applying it is even simpler:

```scala
adrt(IntPairAsLong) {
  class MyClass extends ... {
    // all values of type (Int, Int) in
    // this class are represented as Long
  }
}
```

The `ildl` transformations have a series of desirable properties:

 * maintaining object inheritance (and overriding), even in the presence of data transformations;
 * automatically encoding and decoding values when passing them from/to code that has not been transformed;
 * **transformed scopes interoperate** with encoded data, even if they lie in different files and are separately compiled;
 * unlike macros, transformations can be defined **in the same compilation run** as the transformed program;
 * transformations **work across separate compilation** and can be distributed as Scala objects.

### From here:

 * to learn more about the motivation behind `ildl`, see the **[[Motivation section|Tutorial-~-Motivation]]**
 * to see the transformation in action, visit the **[[Transformation section|Tutorial-~-Transformation]]**
 * or get back to the **[[home page|Home]]**.

