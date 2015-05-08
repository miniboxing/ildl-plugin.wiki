*If you haven't read the [Introduction](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Introduction) and [Getting Started](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started) pages already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

## Problem

## Solution

### Description Object

### Transformed Code 

## Benchmark

### From here:
 * **continue reading the tutorial on [setting up `ildl`](https://github.com/miniboxing/ildl-plugin/wiki/Details-%7C-Setting-up)**
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)


```
> ildl-benchmarks/runMain ildl.benchmark.aos2soa.BenchmarkRunner
...
::Benchmark readingsAverage::
cores: 8
hostname: sun-cpu
jvm-name: Java HotSpot(TM) 64-Bit Server VM
jvm-vendor: Oracle Corporation
jvm-version: 24.76-b04
os-arch: amd64
os-name: Linux
Parameters(size -> 1000000, bench -> direct): 24.776378
Parameters(size -> 1000000, bench -> adrt__): 5.815274
Parameters(size -> 2000000, bench -> direct): 21.114664
Parameters(size -> 2000000, bench -> adrt__): 11.654819
Parameters(size -> 3000000, bench -> direct): 30.608264
Parameters(size -> 3000000, bench -> adrt__): 17.425057
Parameters(size -> 4000000, bench -> direct): 40.771368
Parameters(size -> 4000000, bench -> adrt__): 23.242728
Parameters(size -> 5000000, bench -> direct): 50.807959
Parameters(size -> 5000000, bench -> adrt__): 29.060407
```

In a table:

|  Size      |  Direct (ms) |    ADRT (ms) |
|------------|-------------:|-------------:|
|  `1M elts` |       `24.7` |        `5.8` |
|  `2M elts` |       `21.1` |       `11.7` |
|  `3M elts` |       `30.6` |       `17.4` |
|  `4M elts` |       `40.7` |       `23.2` |
|  `5M elts` |       `50.8` |       `23.1` |

Conclusion: the speedups for the array of struct to struct of array range between **`1.9x`** and **`5x`**.