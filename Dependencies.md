Physics language depends on both other languages and runtime libraries.

## Language dependencies
The language extends [iets3.opensource](https://github.com/IETS3/iets3.opensource), a functional extensible language. This language may be imported through the build script (details on the README of the project) or via a manual build.

It also requires a math library that you may find at http://arxiv.org/abs/0908.3030v3, and which contains some mathematical functions to use with BigDecimal (used for the interpreter or with dimension type).

This dependency is located at `./dependencies/math/` and is included in the project via the language `Physics.iets3.ext.math`.

## Java runtime dependencies
As for the java runtime, the project depends on the above math library plus few other libraries :
- [ode4j](https://github.com/tzaeschke/ode4j) : a java implementation of a C++ 3D physical library
- [processing](https://processing.org/) : a simple rendering library, both for 2D and 3D

These libraries are imported through a gradle script in `./dependencies/java-runtime/` and are included in the project via the runtime module `Physics.java.runtime`.

Their inclusion is not mandatory if you do not wish to run the simulations in java.