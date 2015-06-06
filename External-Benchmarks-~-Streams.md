<img src="images/work.png" alt="Frog Work Ahead">

A stream type has a single constructor. The Stream constructor takes as a parameter a function which takes as a parameter another function with type ```(T => Boolean) => Unit```. A stream holds a function that represents the entire iteration over elements of an array, with another function applied to each one. The
```bool``` return value serves to indicate whether the next consumer down the operator chain should be called on the element or not. The  iteration  itself  is  encoded  as  a  loop . The ```ofArray```
operator   creates   such   a stream with the initial looping function passed as the ```iterf``` function. Intermediate operators (e.g., ```map```) alter these iteration functions and a  terminal  operator  (e.g.,
```fold```)  will  evaluate  the stream  function,  transforming  again  the  iteration  function if  needed.
```fold``` holds  the  state  in  a  separate  accumulator, initializes it according to the passed state, and returns it.

The project uses heavily function types (e.g., ```T => Stream[R]``` for ```flatMap```, ```f: T => R``` for ```map```) where the type parameters can be generic or primitive types. The transformation of the layout of functions employed by the ```miniboxing``` plugin increases performance significantly.

The project uses [JMH](http://openjdk.java.net/projects/code-tools/jmh/) through a necessary wrapper for the build tool that the project uses. The wrapper(sbt plugin) is called [sbt-jmh](https://github.com/ktoso/sbt-jmh).

To explore the scala-streams benchmarks you can either a) clone the project via git clone or b) download the archive, disconnected from git. Afterwards invoke the ```sbt``` console. In summary:

a) git-based exploration:
```shell
git clone git@github.com:biboudis/scala-streams.git
cd scala-streams
git checkout oopsla15
sbt
```

b) archive-based exploration:
```shell
wget https://github.com/biboudis/scala-streams/archive/oopsla15.zip && unzip oopsla15.zip && rm oopsla15.zip
cd scala-streams-oopsla15
sbt
```

To enable or disable the miniboxing plugin use the ```build.sbt``` configuration file. To run the benchmarks enter the command below in the sbt command line prompt. This runs JMH five times, with five warmup iterations, for 1 fork (more are recommended to measure run-to-run variance) and selects only the streams benchmarks included in the paper. More are included in the benchmark file (baseline and scala-views that are omitted for our purposes here).

```
run -i 5 -wi 5 -f 1 ".*streams.*"
```

Generic/Erased
```
[info] Benchmark                           Mode  Cnt    Score    Error  Units
[info] Pipelines.streams_cart              avgt    5  241.107 ± 55.907  ms/op
[info] Pipelines.streams_sum               avgt    5  101.199 ± 11.413  ms/op
[info] Pipelines.streams_sumOfSquares      avgt    5  143.539 ± 11.922  ms/op
[info] Pipelines.streams_sumOfSquaresEven  avgt    5   97.568 ±  3.274  ms/op
```

Enable Miniboxing by enabling (uncommenting) the following declaration:
```
scalacOptions ++= Seq("-P:minibox:mark-all", "-P:minibox:Ykeep-functionX-values")
```
and enter the ```run``` command:
```
[info] Benchmark                           Mode  Cnt   Score   Error  Units
[info] Pipelines.streams_cart              avgt    5  217.280 ±  27.455  ms/op
[info] Pipelines.streams_sum               avgt    5  204.043 ±  19.689  ms/op
[info] Pipelines.streams_sumOfSquares      avgt    5  247.882 ±  98.471  ms/op
[info] Pipelines.streams_sumOfSquaresEven  avgt    5  208.794 ± 113.155  ms/op
```

Enable Miniboxing + the function layout transformation by removing the ```"-P:minibox:Ykeep-functionX-values"``` flag, thus getting the declaration below:
```
scalacOptions ++= Seq("-P:minibox:mark-all")
```
and enter the ```run``` command:
```
[info] Benchmark                           Mode  Cnt   Score   Error  Units
[info] Pipelines.streams_cart              avgt    5  89.362 ± 2.686  ms/op
[info] Pipelines.streams_sum               avgt    5  12.377 ± 0.467  ms/op
[info] Pipelines.streams_sumOfSquares      avgt    5  12.636 ± 1.003  ms/op
[info] Pipelines.streams_sumOfSquaresEven  avgt    5  47.977 ± 6.937  ms/op

```


