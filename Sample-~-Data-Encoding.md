<img src="images/work.png" alt="Frog Work Ahead">

**Come back soon for the final page.**

## Problem

## Solution

### Description Object

### Transformed Code 

## Benchmark

```
> ildl-benchmarks/runMain ildl.benchmark.gcd.BenchmarkRunner
...
Parameters(bench -> direct, jvm_interpreter -> true): 1468.980219
Parameters(bench -> adrt__, jvm_interpreter -> true): 462.675762
...
Parameters(bench -> direct, jvm_interpreter -> false): 30.243494
Parameters(bench -> adrt__, jvm_interpreter -> false): 2.215096
```
In a table:

|  Size       | Target      |  Direct (ms) |    ADRT (ms) |
|-------------|-------------|-------------:|-------------:|
|  `10K runs` | interpreter |    `1469` ms |     `463` ms |
|  `10K runs` | compiled    |    `30.2` ms |     `2.2` ms |
|  `10K runs` | interpreter |   `146.9` us |    `46.3` us |
|  `10K runs` | compiled    |     `3.0` us |     `0.2` us |

Conclusion: the speedups observed range between **`3.2x`** and **`13.6x`**.