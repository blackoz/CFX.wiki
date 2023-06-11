`f@fval = 1.553;`\
`i@ival = 100;`\
`s@sval = "abc";`\
`v@vval = set(3.0, 6.3, 1.4); // vector data`\
`f[]@aval = array3.5, 2.5, 1.0, 6.0); // array data`\

# Overview
Several nodes in Houdini let you write short VEX expressions or snippets of VEX code. For example, the Attrib Wrangle geometry nodes; Geometry Wrangle, and Gas Field Wrangle dynamics nodes, and particle dynamics nodes.

These VEX expressions run on each element (point, particle, primitive, voxel, depending on the node type) passing through the node. The code can read the values of node parameters and geometry attributes, and set special variables to change values in the input geometry.

>**Tip**\
>The Python SOP is similar but lets you edit geometry using a Python snippet.

# Why VEX for ad-hoc modifications?
For performance reasons, Houdini is moving toward doing ad-hoc geometry modifications with VEX operating on attributes, rather than HScript expressions operating on local variables and external channel references.

* Using VEX and attributes has major performance benefits over HScript expressions and local variables. It runs faster and automatically supports threading and parallel computation.

* Working directly on attributes instead of local variables actually has some ease-of-use advantages, since the naming of local variables could be inconsistent with the underlying attribute’s name, and inconsistent from node to node.

* In HScript expressions, getting the value of an attribute that didn’t already have a local variable mapping set up in the node was a chore (for example, point(opinputpath(".",0), $PT, "my_var", 0)). In VEX this is much easier: v@my_var. Since technical work in Houdini often revolves around attributes, this can actually make VEX expressions a lot simpler than the equivalent HScript expressions.

* Passing information down the network on attributes is inherently friendlier to parallel processing than using external references on later nodes to data on earlier nodes.

* Currently, VEX operations are supported inside [compiled SOP blocks](https://www.sidefx.com/docs/houdini/model/compile.html), but HScript expressions using local variables cannot be compiled.

* VEX has gained equivalents of most HScript expression functions, and is easier to use for things like array and string processing, with conveniences such as Python-like array/string slicing and Python like dictionaries.

As users work on ever-larger and more complex geometry, threading and parallel processing become more and more important to get acceptable performance. This simple fact is the reason why VEX will only become more widely used to replace HScript expressions for ad-hoc geometry manipulation.

HScript will probably always be available for certain jobs where it’s handier than VEX. For geometry manipulation, however, wrangling and VEX/VOPs is the way forward, and it’s worthwhile to learn the new workflow.


# Syntax

A VEX snippet parameter lets you enter a snippet of [VEX code](https://www.sidefx.com/docs/houdini/vex/index.html). See the list of [VEX functions](https://www.sidefx.com/docs/houdini/vex/functions/index.html).

VEX has a concept of “contexts”. Some functions are only available in certain contexts (for example, functions for accessing geometry information in the SOP context). A VEX snippet runs in the CVEX context.


# Gotchas

* Each statement must end with a semicolon (;)!

* // and /* ... */ can be used for comments.

* In VEX, trigonometry functions such as [sin](https://www.sidefx.com/docs/houdini/vex/functions/sin.html) and [cos](https://www.sidefx.com/docs/houdini/vex/functions/cos.html) use radians, not degrees.

* Vector attributes are handled as @v.x rather than $VX. That is, you get one @v vector value of which you access the x, y, or z component using dot notation, rather than getting three separate variable $VX, $VY, and $VZ.

* [rand](https://www.sidefx.com/docs/houdini/vex/functions/rand.html) produces vector noise when applied to a vector variable. This can be unexpected, like in the force example, where you may have expected all components of the force to be randomized equally by @id. Use a float() cast to force it scalar.

* [Setting geometry attributes](https://www.sidefx.com/docs/houdini/vex/snippets.html#setgeoattrs) in different ways has different effects that can be confusing if you don’t know what’s going on. See [the explanation of how setting geometry attributes works](https://www.sidefx.com/docs/houdini/vex/snippets.html#setgeoattrs) for more information.