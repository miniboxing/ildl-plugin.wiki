## Running the Benchmarks

```shell
cd ildl-plugin
sbt
```

In the sbt menu enter the ```ildl-benchmarks/run``` command and then you are presented with the benchmark selection menu:

```
Multiple main classes detected, select one to run:

 [1] ildl.benchmark.deforest.BenchmarkRunner
 [2] ildl.benchmark.gcd.BenchmarkRunner
 [3] ildl.benchmark.aos2soa.BenchmarkRunner
 [4] ildl.benchmark.hamming.BenchmarkRunner

Enter number: 
```

Enter a number in 1-4 to select the corresponding benchmark.

You can find additional information for each benchmarks in the wiki pages:

1. ```ildl.benchmark.deforest``` demonstrates optimization of operations executed through deforestation [learn more](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Deforestation)
1. ```ildl.benchmark.gcd``` demonstrates memory-efficient data encoding [learn more](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Data-Encoding)
1. ```ildl.benchmark.aos2soa``` demonstrates optimization of the underlying collection storage [learn more](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Array-of-Struct)
1. ```ildl.benchmark.hamming``` demonstrates access-efficient collections [learn more](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Efficient-Collections)




