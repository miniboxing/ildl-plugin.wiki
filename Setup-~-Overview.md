In this section we describe the steps to set-up ildl-plugin by building it from source.

## Prerequisites
- Install [Java 7](https://java.com/en/download/manual_java7.jsp) (our benchmarks have been executed on Java 7, although they should also run on Java 8)
- Install sbt 0.13.1 following the directions in the sbt installation
[guide](http://www.scala-sbt.org/release/tutorial/Setup.html#Installing+sbt).

## Build
First clone the github repository.

```
$ git clone git@github.com:miniboxing/ildl-plugin.git
```

Then switch to the plugin directory and start `sbt`:

```
$ cd ildl-plugin
$ sbt compile
```

Once the plugin is compiled, you can run the test suite:

```
$ sbt test
...
Compiling benchmark-lazylist.scala                                     ... [ OK ]
Compiling bridges-1-repr.scala                                         ... [ OK ]
Compiling bridges-2-reprs.scala                                        ... [ OK ]
Compiling coerce-complex-1.scala                                       ... [ OK ]
Compiling coerce-complex-2.scala                                       ... [ OK ]
Compiling coerce-simple.scala                                          ... [ OK ]
Compiling constructors.scala                                           ... [ OK ]
Compiling error-high-1.scala                                           ... [ OK ]
Compiling error-high-2.scala                                           ... [ OK ]
Compiling error-high-3.scala                                           ... [ OK ]
Compiling extensions-basic-implicit.scala                              ... [ OK ]
Compiling extensions-basic.scala                                       ... [ OK ]
Compiling extensions-generic-implicit.scala                            ... [ OK ]
Compiling extensions-generic.scala                                     ... [ OK ]
Compiling feature-high.scala                                           ... [ OK ]
Compiling freestyle-1.scala                                            ... [ OK ]
Compiling freestyle-2.scala                                            ... [ OK ]
Compiling freestyle-3.scala                                            ... [ OK ]
Compiling hamming-issue.scala                                          ... [ OK ]
Compiling inject-accessors-2.scala                                     ... [ OK ]
Compiling inject-accessors.scala                                       ... [ OK ]
Compiling scopes-collaborating-2.scala                                 ... [ OK ]
Compiling scopes-collaborating.scala                                   ... [ OK ]
Compiling scopes-conflicting-cascade.scala                             ... [ OK ]
Compiling scopes-conflicting-repr.scala                                ... [ OK ]
Compiling scopes-conflicting-same-high.scala                           ... [ OK ]
Compiling scopes-nested.scala                                          ... [ OK ]
Compiling scopes-pickling.scala                                        ... [ OK ]

  28 tests ran, all good :)
```

Now that you have installed the `ildl-plugin` locally, you can [run the benchmarks](https://github.com/miniboxing/ildl-plugin/wiki/Benchmarks-%7E-iLDL) as well.

### From here:
 * **[run the `ildl-plugin` benchmarks](https://github.com/miniboxing/ildl-plugin/wiki/Benchmarks-%7E-iLDL)**
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)
