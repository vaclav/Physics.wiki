# Basic concepts

A simulation is composed of physical objects, grouped into worlds.

The language allow to define worlds, composed of objects and inclusions of other worlds.

## Defining objects

A physical object has many properties to be set, the properties important for motion are located at the beginning of the definition, whereas other properties (such as color or how the collision is handled) are regrouped in the styles section.

The forces applied and the styles of the object can be inherited from abstract objects. If not parent is specified to an object or abstract object, its parent will be BaseObject by default.

### Object properties
| Name | Description | Mandatory | Useful concepts | Example |
|------|-------------|-----------|-----------------|---------|
| Mass | Mass of the object | true | unit expression | 50 kg |
| Position | Initial position of the object in the current world | true | coordinates | cartesian coordinates[0, 0, 0] |
| Velocity | Initial velocity of the object | false | coordinates | spherical coordinates[r=3 mps, tetha=pi * 1 rad, phi = 0] |
| Rotation | Initial rotation of the object | false | rotation | euler angles rotation |
| Rotation speed | Initial angular velocity | false | coordinates | cartesian coordinates[3 rad*s^-1, 0, 3 deg / 1 h] |


### Object styles / properties

| Name | Description | Possible values | Default value (BaseObject) |
|------|-------------|-----------------|----------------------------|
| Pause on collision | Whether the simulation is paused upon collision | true, false | false |
| Emit light | Whether the object emit light | true, false | false |
| Collision reaction | Reaction of the object when colliding with another object | merge, elastic reaction, ignore, dissapear | elastic reaction |
| Texture | Texture applied during rendering | Color, Picture | Color(fill=white, stroke=black) |
| Shape | Shape of the object | box, sphere | sphere |
| Box size [xyz] | Size of a side of a box (applied if shape = box | Length | Side of a cube with volume mass * 1 m³/kg |
| Sphere radius | Radius of a sphere (applied if shape = sphere) | Length | Radius of a sphere with volume mass * 1 m³/kg |
| Trace | Trail following the object trajectory | Enabled, Disabled | Disabled |

## Defining forces

There is many possibilities to add a force to an object or an abstract object :
- static force : linear force with optional application point, computed once and applied constantly
- dynamic force : linear force with optional application point, computed at each iteration
- moment force : rotational force, expressed in N.m, computed at each iteration
- conditional force : wraps a force that is applied only if the condition is met
- abstract force : call a defined abstract force, providing arguments

For most forces you can define to make an expression `relative`, it would have a different meaning depending on the expression that will be relative : 
- application point : the provided point is relative to the object _position_ and _rotation_
- linear force and moment : this provided vector is relative to the object _rotation_

You can define separate abstract forces, which is using the same possibilities listed above, but can use some custom arguments.

## Running a simulation

In order to simulate the behavior of a given world, you need to define a Simulation.

Simulation have many properties you can specify :

| Name | Description | Mandatory | Example |
|------|-------------|-----------|---------|
| World | The world to simulate | true | SampleWorld
| Simulation speed | Duration of a real time second in the simulation (for huge simulations the time may go slower than the provided rate) | false | 1 min
| Simulation scale | Rendering scale of the simulation, does not impact the size viewed from the camera, this option is to use when the objects and distances are really small or really big and only impact the precision of the rendering (it is recommended to have a scale that fits you smallest object in case of issues) | false | none
| Camera position | Position of the camera | false | current world.myObject.position + [30m, 0, 0]
| Camera focus | Focus of the camera | false | current.myObjectToSee
| Override rules | Replacements for specific values in the simulation | false | current world.myObject.mass = 67 kg
| Metrics | Metrics to display during runtime, for expressions with units the unit is displayed automatically | | Distance with origin = current world.myObject.distance with([0,0,0])
| Alternative views | Alternative views of the simulation that will be displayed next to the original one, you may define override rules or specific metrics for your alternative view | | alternative view +> override rules +> current world.myObject.texture = color(red, none)|
