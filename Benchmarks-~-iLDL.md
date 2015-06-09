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

[1] ildl.benchmark.deforest - Optimizing the operations executed through deforestation [link](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Deforestation)
[2] ildl.benchmark.gcd      - Memory-efficient data encoding [link](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Data-Encoding)
[3] ildl.benchmark.aos2soa  - Optimizing the underlying collection storage [link](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Array-of-Struct)
[4] ildl.benchmark.hamming  - Access-efficient collections [link](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Efficient-Collections)




