The `ildl` plugin in Scala allows programmers to define custom transformations and apply them to local scopes without affecting the program correctness. Using `ildl`, we were able to optimize the way [data is stored and manipulated](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Data-Representation) in our programs, to [improve the way collections handle their elements](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Container-Replacement), to [perform deforestation](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Deforestation) and to [optimize arrays of structs](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Array-of-Struct), producing speedups between **`1.8x`** and **`13x`**. 

But before we go on to the [Getting Started section](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started), let's take a a minute to motivate this work: Why we need custom transformations that apply to local scopes?

## Motivation

**Abstraction** is a programmer's best friend. When we think about an `Actor` we don't think about the exact machine it is running on, the possible failures or how we communicate to that actor. Instead, we see it as an entity which can send and receive messages, wherever it is. Similarly, when we think about a `Matrix`, we don't think whether it's dense or sparse, whether it's stored in a row- or column-major format or how the standard operations are implemented. Instead, we focus on the algorithm we're implementing using actors and matrices, on the higher-level goal. 

**Domain-specific libraries** naturally answer the need for abstraction. Following the brilliant [Growing a Language presentation by Guy Steele at OOPSLA 1997)](https://www.youtube.com/watch?v=_ahvzDzKdB0), modern languages expose a very small set of core concepts, such as values, methods and classes and allow libraries to extend the syntax to expose new domain-specific exposing new concepts, that the programmer can readily use. We have actor libraries, linear algebra libraries, cluster management libraries, image editing libraries and so on. Each of these expose concepts from their own domain and allow us 

However, abstraction and 

**Why Do We Need Custom Transformations?**

We'll be looking into four main points here:
 * Abstraction
 * Libraries
 * Optimization
 * Transformations

These steps will naturally guide us to understand why custom transformations are necessary.

**Abstraction** is a programmer's best friend. Consider:

![X(t}](http://upload.wikimedia.org/math/2/e/7/2e7d6dce07cd9ad4da7e99620e42837e.png) <br/>
![Y(t)](http://upload.wikimedia.org/math/f/d/3/fd3b359a461578ccdc670e50712579f6.png)

Some lucky readers may remember these equations correspond to an ellipse. 
Still, a much easier way to phrase this is:

```
  new Ellipse(a, b).tr(X_c, Y_c)
```

What we've done is to abstract over the 

The Scala `ildl-plugin` allows programmers to define high-level, custom and scoped transformations. Let's go through these three qualities:
 * **high-level** means they are specified in the Scala programming language, without the need for a special transformation domain-specific language
 * **custom** because they are allowed to change the data representation and operation behavior 
 * **scoped** because they need not be globally applied -- instead, they can be applied only to those parts of the program 


There are many use cases, including [specializing the data structures](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Data-Representation), [replacing collections by more efficient ones](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Container-Replacement) in a safe way and performing [deforestation automatically](https://github.com/miniboxing/ildl-plugin/wiki/Sample-%7C-Deforestation).

## Motivation

Performing transformations by hand is tedious and error-prone. For example, let's take a procedure that blurs an image by averaging the pixels around it. At its core lies a method that blurs a single pixel, which we called `getBlurredPixel`. Given the original image, the `(x,y)` coordiantes and the size of the box used for blurring, it outputs the value of the blurred pixel.

This is done in three steps:
 * first compute the limits of the blurring, so it doesn't attempt to read outside the image
 * then sum up each component (red, green and blue) 
 * compute the number of pixels added and the average value
 * return it

The method is given below:

```scala
  def getBlurredPixel(img: Array[RGBA], x: Int, y: Int, wid: Int): RGBA = {
    // limits:
    val x_min = clamp(x - wid, 0, img.width - 1)
    val x_max = clamp(x + wid, 0, img.width - 1)
    val y_min = clamp(y - wid, 0, img.height - 1)
    val y_max = clamp(y + wid, 0, img.height - 1)
    // computing r,g,b:
    var r: Long = 0
    var g: Long = 0
    var b: Long = 0
    for (x <- x_min until x_max; y <- y_min until y_max) {
      val pix = img(x, y)
      r += getRed(pix)
      g += getGreen(pix)
      b += getBlue(pix)
    }
    // averaging:
    val count = (x_max - x_min + 1) * (y_max - y_min + 1)
    val color = getRGBA(r / count, g / count, b / count, 0)
    // debug/test suite:
    debug_print(s"Blurred pixel at ($x, $y) has value: ($r, $g, $b) and for $count pixels and RGBA value $color.")
    // return:
    color
  }
```

You might have heard ([and it's true for many architectures](https://software.intel.com/en-us/forums/topic/306267)) that performing operations on floating-point numbers is faster than performing them on long integers, thanks to the dedicated hardware support, such as the SSE processor extensions. Let's assume the programmer who maintains this piece of code decided to try this out by hand, replacing the type of values `r`, `g` and `b` by `Double`. 

```scala
    var r: Double = 0
    var g: Double = 0
    var b: Double = 0
```

When the progrmmer tries to compile the program, the following message gets output:

```scala
$ scalac intro_hand.scala 
intro_hand.scala:24: error: type mismatch;
 found   : Double
 required: Long
    val color = getRGBA(r / count, g / count, b / count, 0)
                          ^
intro_hand.scala:24: error: type mismatch;
 found   : Double
 required: Long
    val color = getRGBA(r / count, g / count, b / count, 0)
                                     ^
intro_hand.scala:24: error: type mismatch;
 found   : Double
 required: Long
    val color = getRGBA(r / count, g / count, b / count, 0)
                                                ^
three errors found
```

Oh, yes, those the `getRGBA` method expected `Long`, not `Double`. Let's patch that up:

```scala
    val color = getRGBA(r.toLong / count, g.toLong / count, b.toLong / count, 0)
```

Great, now it compiles and it's almost 2x faster. And the images look identical. We've transformed the program correctly by hand! No need for complex `ildl-plugin` transformations! Yeeey!

... erm, no, not yet. Running the test suite, it produces an error:

```scala
- Blurred pixel at (5, 5) has value: (902, 1301, 807) and for 9 pixels and RGBA value 1687181568.
+ Blurred pixel at (5, 5) has value: (902.0, 1301.0, 807.0) and for 9 pixels and RGBA value 1687181568.
```

We missed the debugging print, which did not force us to corece `r`, `g` and `b` to `Long`. This string, which was used here for debugging, could as well have been used to communicate to an external program, which could have choked on the input, **this time in production**.

Therefore, we need an automated transformation that will automatically make sure our code is correct. The next section, [Getting Started](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-|-Getting-Started) will explain how the `ildl-plugin` can improve the situation.

### From here:
 * **continue reading the [Getting Started page](https://github.com/miniboxing/ildl-plugin/wiki/Tutorial-%7C-Getting-Started)**, where we discuss how to automate this transformation using the `ildl-plugin`
 * get back to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)