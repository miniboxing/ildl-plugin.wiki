<img src="http://scala-miniboxing.org/images/ildl-logo.png" alt="ildl logo" width="100" align="right">
The `ildl` plugin for Scala allows programmers to define custom transformations for their code. In turn, the transformations allow the compiler to optimize the data encoding, storage and operations, resulting in faster executions and a lower memory footprint. On our benchmarks, `ildl` transformations induced speedups between **`1.8x`** and **`13x`**. 

* Tutorial:
 * [[Introduction|Tutorial-~-Introduction]]
 * [[Motivation|Tutorial-~-Motivation]]
 * [[Transformation|Tutorial-~-Transformation]]
 * [[Exploring the Source Code|Tutorial-~-Source-Code]]
* Sample transformations:
 * [[Memory-efficient data encoding|Sample-~-Data-Encoding]]
 * [[Access-efficient collections|Sample-~-Efficient-Collections]]
 * [[Optimizing the operations executed through deforestation|Sample-~-Deforestation]]
 * [[Optimizing the underlying collection storage|Sample-~-Array-of-Struct]]
* Specific details:
 * [[Transformation Description|Details-~-Transformation-Description]]
 * [[Scope Nesting|Details-~-Scope-Nesting]]
 * [[Object model and Bridges|Details-~-Object-Model]]
 * [[Transforming Generics|Details-~-Generics]]
* Running `ildl`:
 * [[Trying the ildl-plugin in a virtual machine|Setup-~-VM]]
 * [[Setting up the ildl-plugin locally|Setup-~-Overview]]
 * [[iLDL Benchmarks: Streams|Benchmarks-~-iLDL]]
 * [[External Benchmarks: Streams|External-Benchmarks-~-Streams]]
 * [[External Benchmarks: Vectors|External-Benchmarks-~-Framian-Vectors]]

Enjoy!

