## User issues
### We cannot see anything on the simulation / The rendering of some objects seems a bit broken

Setting the camera position and have a good visualization might be tricky, you can follow the guidelines described in the [basic concepts page](./Basic-concepts).

Also, if you are using really big distances and sizes, or really small ones, you might need to adjust the **simulation scale** in your simulation properties.

You need a scale which is not too large (if the scale if greater or close than your object size, your objects might not be rendered) and not too small (rendering really big objects compared to the scale might cause some minor rendering issues).

**Quick fix :** set the simulation scale to the **size of your smallest object divided by ten**


### I am unable to add numbers to an expression

This issue might be related to [a iets3.opensource issue](https://github.com/IETS3/iets3.opensource/issues/329). If simpleTypes is not imported in your current model, or you imported it after the creation of your model, it might not be updated yet.

**Quick fix :** import org.iets3.core.expr.simpleTypes (if not already included via the Physics devkit or manually) and restart MPS

**Wiki Todo:** remove the restarting MPS part when [the linked issue is resolved](https://github.com/IETS3/iets3.opensource/issues/329)

### Unable to write the value of my abstract force argument
Abstract force call are a bit specific regarding their arguments edition.

You have to specify an argument you first want to fill (`<ctrl> + <space>` in the empty parenthesis to choose), or insert a missing one by pressing enter (when done with an argument, just press enter or `,` to fill the next one).

## Developer issues
### The `:~:` (comparable) operator is not working as expected

The :~: operator is not supported by default in kernelF, instead there is some helper function implemented.

**See :**
- org.iets3.core.expr.base.typesystem.TypingHelper
- jetbrains.mps.samples.Physics.typesystem.TypeComparisonHelper (extension of the above method to support "zero values" comparison with numeric types only)
- jetbrains.mps.samples.Physics.typesystem.typeof_CartesianCoordinates (example of use with dimensions)
