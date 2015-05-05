*If you haven't read the [Introduction](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Introduction) and [Getting Started](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started) pages already, it's a good time to do so, as this benchmark description assumes familiarity with the `ildl-plugin`.*

### From here:
 * **continue reading the tutorial on [exploring the source code, tests and samples](https://github.com/miniboxing/ildl-plugin/wiki/Details-%7C-Source-Code)**
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)

In this section we describe the steps to set-up ildl-plugin by building it from source from the included script.

## Prerequisites
- Install Scala 2.11.5 following the directions in the Scala Programming Language
installation [guide](http://scala-lang.org/download/install.html).
- Install sbt 0.13.1 following the directions in the sbt installation
[guide](http://www.scala-sbt.org/release/tutorial/Setup.html#Installing+sbt).

## Build
First clone the github repository.

```shell
git clone git@github.com:miniboxing/ildl-plugin.git
```

Build the plugin by using the bundled script: ```ildl-scalac``` for the Scala
compiler bundled with our ildl-plugin.

```shell
./ildl-scalac <source_file>
```

Let the ```ildl-scalac``` script build. This will embed the compiler with the plugin by
creating the appropriate shell variables (is done automatically). We also offer the script ```ildl-scala``` for firing up the Scala Repl interpreter.

The compiler has been enhanced with 4 new compiler phases:
- ildl-postparser that runs after parsing
- ildl-inject that takes typed trees and performs the inject phase of the ildl
- ildl-bridge, ildl-coerce, ildl-commit which run sequentially.

You can use the compiler as the regular ```scalac``` command line tool.

## Tests
To run the test suite that comes with the ildl-plugin you can use the sbt command:

``` shell
sbt tests
```

This command compiles all tests in the directory ```ildl-plugin/tests/correctness/resources/tests``` and validates the expected AST transformations.

## Benchmarks
For benchmarks we use ScalaMeter. ScalaMeter is a microbenchmarking and performance regression testing framework for the JVM. It provides benchmark automation, reporting and it eliminates the noise of some optimizations that the dynamic compiler may employ and disturb the results.