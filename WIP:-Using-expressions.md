Expressions are a really important part of the Physics language. They are used almost everywhere and are what is making the language convenient to use.

This page shows the expressions available in the language.

## KernelF expressions

Since Physics inherit from kernelF, all the expressions available in kernelF are available in Physics. You can find some examples in their reference paper at [http://voelter.de/data/pub/kernelf-reference.pdf](http://voelter.de/data/pub/kernelf-reference.pdf).

### Common expressions
The most common expressions to know are the binary operators : plus +, minus -, divide /, multiply * and logical operators : and &&, or ||, equals ==, less than <=.

#### Conditions
You can use condition expressions such as `if 3 * 5 < 10 then 100 else 0`. The condition must be some boolean expression (logical operation, `true`, `false`...) and both alternative should have the same type.

#### Blocks and values
In some cases you might want to store some value somewhere, and use multiple lines with intermediate results. That's what value and block expressions are for.
- A value expression allow to define an intermediate result and can be referenced in subsequent expressions
- A block expression contains multiple expressions, the last one will become the value of the block

For example, the block below will have a value of 8.
```java
{
  val a = 3
  val b = 5
  b + a
}
```

Here is another example of a block expression inside a cartesian coordinates definition.
```java
cartesian(x = {
  val distance = [50 km]
  distance / [5 h]
}, y = [3 mps], z = [4 mps])
```

#### Mathematical expressions
Some mathematical expressions are also available, such as `cos`, `sin` or a sum expression.

## Dimensional expressions
In the physics language, you may not only use plain numbers, you can define their dimensions (such as length, time, speed...).

You can specify a unit on regular numbers anywhere in the simulation by inserting its name on the right. Typing `5 m` will insert a unit expression with a value of 5 (m) and with "length" as dimension.

To see the list of units available, hit `<space>` on the right of a number, then press `<ctrl> + <space>` to display the possibilities.

When the dimensions are compatible, you can use any kind of addition operations, like `[5 m] + [5 km]`.

You may also combine dimensions with multiplying operations, such as `[3 mps] + [4 m] / [1 h] + [1 km] * [1 h^-1]` 

### Strip the dimension
By default, the dimension of a number propagate to its surrounding expression (`[3 mps] * 5 / 1` will have a dimension of `speed`). In some case you might want to use the actual value of the expression.

## Vector expressions
Vectors, or coordinates, are used in a lot of places (such as position or velocity definition). You have many way to define them.

### Cartesian coordinates
Cartesian coordinates are the easiest way to define a vector. You need to specify 3 expressions, one for each 3D coordinate (x, y and z). The types / dimension of the components must match (you cannot set `[5 m]` to x and `[1 mps]` to y).

To insert cartesian coordinates, type `cartesian coordinates` and hit `<ctrl> + <space>` (you may press `<ctrl> + <space>` before finishing typing).

### Spherical and cylindrical coordinates
Spherical coordinates allow to define a vector from a distance and 2 angles ([https://en.wikipedia.org/wiki/Spherical_coordinate_system](https://en.wikipedia.org/wiki/Spherical_coordinate_system)), whereas cylindrical coordinates use two distances and one angle ([https://en.wikipedia.org/wiki/Cylindrical_coordinate_system](https://en.wikipedia.org/wiki/Cylindrical_coordinate_system)).

The angles should have the `angle` dimension (using units such as `rad` or `deg`), the distances may be any kind of value (any or no dimension) and will define the dimension used within the vector.
