## Adding custom styles
Styles provide a generic way to add optional / inherited properties for objects. Here is how to add a new style in the language.

We will take for example a style allowing an object to have its **rendered** position mapped to a custom position.

### Creating a style key
The first step to define a new style is to provide a **style key** concept. The style key serve both when defining the style value or referencing to it.

You have to create a concept extending the StyleKey concept and provide an alias. You may optionally implement the `IUseSpecificExpressions` interface, it is to restrain the kind of expressions that can be used as values for your style (if not implemented, any expression may be used, there will still be type checking to prevent the user from entering wrong values).
```java
concept RenderAtStyleKey extends    StyleKey
                         implements IUseSpecificExpressions

  alias: render-at

  << ... >>
```

Unless you want to add additional accessor fields to your key, there is no need to define an editor for your key (default one is implemented in StyleKey).

### Create expressions for your style (optional)
Now we have a style key, we may define the expression that will be used for this key. In our example, we will make two concepts : 
- RenderPosMapperExpr : a concept that contains an expression mapping the current position to the target expression
- ActualPosExpr : a concept referencing the current position

RenderPosMapperExpr must be an expression in order to be used as a style, but we may want to restrict its use outside of styling context, so we will extend the `StyleSpecificExpression` concept. As for `ActualPosExpr`, we can define some contraint to make sure there is a `RenderPosMapperExpr` ancestor.

```java
concept RenderPosMapperExpr extends StyleSpecificExpression
                            implements <none>

  alias: render position mapper
 
  children: 
  mapper : Expression[1]  
 
  << ... >>

concept ActualPosExpr extends StyleSpecificExpression

  alias: actual position
 
  << ... >>
```
### Bind the style key and values expressions together

In order to have type checking for the expression, we need to specify the type of both our style key and our custom expressions.

If we used regular types as target (such as lambdas, numbers, vectors...) we could use them for typing. But in our case there is a custom expression, available only for this style key. The easiest way is to use the style key directly as a type (for more complex expressions / styles keys or expressions used outside of style, define custom types).

```java
inference rule typeof_RenderPosMapperExpr {                        
  applicable for concept = RenderPosMapperExpr as mapper
  applicable always                                    
  overrides false                                      
                                                       
  do {                                                 
    typeof(mapper) :==: <RenderAtStyleKey()>;          
  }                                                    
}

inference rule typeof_RenderAtStyleKeyr {                        
  applicable for concept = RenderAtStyleKey as mapper
  applicable always                                    
  overrides false                                      
                                                       
  do {                                                 
    typeof(mapper) :==: <RenderAtStyleKey()>;          
  }                                                    
}                                                     
```

Then since we extended the interface `IUseSpecificExpressions` in `RenderAtStyleKey` we may override its method which return the root concept associated with the style.
```java
concept behavior RenderAtStyleKey {
  public virtual concept<> getSpecificExpressionConcept() 
  overrides IUseSpecificExpressions.getSpecificExpressionConcept { 
    return concept/RenderPosMapperExpr/; 
  }
 
}
```
**Note:** the expressions we defined may actually be replaced by a kernelF lambda expression, in which case we would only need to set the type of our style key to the function type `(vector<real[length]> => vector<real[length]>)` and the concept returned for `getSpecificExpressionConcept` to `ShortLambdaExpression` (or `ILambdaLike`).

### Provide a default value for your style
All styles need to have their default value defined in the `BaseObject` abstract object (`Physics.baseobject` accessory model) unless the runtime in every target language handle values that are not set.

```java
Abstract object BaseObject with supertype (BaseObject)
  Styles: 
    shape : sphere
    // ...
    render-at: render position mapper { mapper: actual position }
    // ...
```

### Generate the style (Java)
Style specific implementation apart, here is how is goes in the java runtime as for styles :
- When the object is initialized, all the properties (styles) are set in a `PropertiesBuilder` (`Physics.java.runtime.objects.rendering.builder`) object, using the `PropKey` enum
- After all the properties are set and the object initialized, the properties are applied on the `PhysicalEntity` though the `PropertiesBuilder.applyOn` method before the simulation starts
- The simulation starts, and the `PhysicalEntity` react accordingly to the properties that were set

Adding your style to the runtime would require (keeping the same process) the following steps:

#### Adding your style key in the `PropKey` enum
You just have to add a member. If your key is more complex (let's say you have some kind of style key acting like an array), you would need to refactor the `PropertiesBuilder` map to support that (using a string key would be the easiest way to go, and would allow to keep the current enum using their name as string in the map).

#### Implement your style behavior in the runtime
There is no guideline on this, since every style might result in different implementation.

In our example it would involve providing a callable object to the `PhysicalEntity`, that would be called in the `render` method to compute the rendered position, and apply it in the translation instead of the actual position.

#### Build your property in the `PropertiesBuilder.applyOn` method
If your style requires heavy java objects or multiple styles values (it goes this way for the object shape), your can define here how the object are instantiated and applied to the physical entity.

Another way to go to prevent redundancy is to access the values directly in the `PropertiesBuilder` on runtime.

#### Generate code
Now the runtime can support your style, you need to have its values generated.

In the java generator, you can map your styke key concept to the `PropKey` member in the `StyleToPropKey` template switch. If you have style specific expressions, you may define their generated value in the `StyleToValue` template switch (if your expression is also meant to be used elsewhere, define it in `ExpressionToExpression` instead).
``` java
template switch StyleToPropKey extends <none>
  << ... >>
  cases:
    [ concept RenderAtStyleKey ] --> <T  PropKey.RENDER_AT  T> 



template switch StyleToValue extends ExpressionToExpression
  << ... >>
  cases:
    [ concept RenderPosMapperExpr ] --> <T  todo  T> 
    [ concept ActualPosExpr ] --> <T  todo  T> 
```