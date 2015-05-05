*If you haven't read the [Introduction](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Introduction) and [Getting Started](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started) pages already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

## Problem

## Solution

### Description Object

### Transformed Code 

## Benchmark

### From here:
 * **to continue reading the samples and benchmarks series, jump to the [deforestation example](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Deforestation)**
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)


```
> ildl-benchmarks/runMain ildl.benchmark.hamming.BenchmarkRunner
...
Parameters(bench -> direct, jvm_interpreter -> true): 271.93535
Parameters(bench -> adrt__, jvm_interpreter -> true): 151.61195
...
Parameters(bench -> direct, jvm_interpreter -> false): 4.937213
Parameters(bench -> adrt__, jvm_interpreter -> false): 1.652576
```

In a table:

|  Size       | Target      |  Direct (ms) |    ADRT (ms) |
|-------------|-------------|-------------:|-------------:|
|  `10K elts` | interpreter |        `272` |       `4.94` |
|  `10K elts` | compiled    |        `152` |       `1.65` |

Conclusion: Using the nested ADRT scopes allows the code to run between **`1.79x`** and **`3x`** faster.