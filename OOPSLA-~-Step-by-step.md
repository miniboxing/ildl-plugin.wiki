<img src="http://scala-miniboxing.org/images/ildl-logo.png" alt="ildl logo" width="100" align="right"> 

This guide mainly follows the `ildl-plugin` documentation wiki content (see the [[Home page|Home]]). We suggest following the guide in this order, but you start and end wherever you want: 

 * **The [introduction](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7E-Introduction) and [example](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7E-Example-%28Part-1%29)** offer a soft introduction to the project scope and the syntax used. It prepares the ground for understanding `ildl` transformation objects and their syntax.
 * **The [four sample transformations](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7E-Data-Encoding)** correspond to the four benchmarks presented in the paper. However, having much more room compared to the paper, we took our time to describe the problem and the `ildl` transformations. Therefore, we strongly suggest reading the entire chapter. Furthermore, following OOPSLA reviewer suggestions, we expanded the examples to show intermediate transformations, commenting on the speedup resulting from each transformation, giving a reusable insight into which transformations are most beneficial on the JVM platform.
 * **The [benchmarks chapter](OOPSLA-~-iLDL-Benchmarks)**, shows how to run both the four sample transformations locally and the additional two external benchmarks shown in the OOPSLA paper.
 * **The in-depth discussions** on [writing transformation objects](https://github.com/miniboxing/ildl-plugin/wiki/Details-%7E-Transformation-Description), [nesting scopes](https://github.com/miniboxing/ildl-plugin/wiki/Details-%7E-Scope-Nesting) and [the object model and generics](https://github.com/miniboxing/ildl-plugin/wiki/Details-%7E-Object-Model) are probably most interesting for developers trying to use the `ildl-plugin` in their daily work. These in-depth discussions give an exhaustive walk-through of the key `ildl-plugin` features.
 * **The [hacking the plugin chapter](Transformation Pipeline|Tutorial-~-Transformation)** is aimed at other researcher who would like to use the `ildl-plugin` plugin in their own projects.
<br/>

<img src="https://github.com/miniboxing/ildl-plugin/wiki/images/work.png" width="200" align="right" hspace="20px" alt="Frog Work Ahead">
Please note that some of the wiki pages are still in flux as we are experimenting with different ways to organize all the material. Still, **we hope you will have a nice time exploring the plugin!**

<!--<br/><br/><br/>
<img src="http://scala-miniboxing.org/images/ildl-logo.png" alt="ildl logo" width="100%" align="right">-->
