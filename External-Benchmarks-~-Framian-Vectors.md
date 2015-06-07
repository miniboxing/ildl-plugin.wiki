<img src="images/work.png" alt="Frog Work Ahead">

The Framian Vector implementation is an exploration into deeply specializing the immutable ```Vector``` bulk storage without using reified types or specialization. The goal of that project is to create a vector datatype, that mapping over it, can match the performance of a hand-optimized c-like iteration. The authors relied on hand-written specialized code assisted by runtime reflection and casts and they manage to achieve their goal.

```shell
git@github.com:biboudis/optimistic-spec-article.git
cd optimistic-spec-article
sbt
```

The project is divided into 5 attempts towards the goal and the thought process was documented at the [pellucid blog](http://io.pellucid.com/blog/optimistic-respecialization).