### rint
Returns the closest whole number to n. For vectors, this is done per-component.

`float  rint(float n)`
`<vector> rint(<vector>v)`
<br />
<br />    
### npoints    
Returns the number of points in the input or geometry file.

`int  npoints(<geometry>geometry)`
<br />
<br />    
### nprimitives<br />    
Returns the number of primitives in the input or geometry file.

`int  nprimitives(<geometry>geometry)`
<br />
<br />    
### hou.parm 
Given a path string, return a Parm object. Return None if the path does not refer to a parameter.

parm(path) → [hou.Parm](http://127.0.0.1:4364/hom/hou/Parm.html) or None

If the path starts with a /, Houdini will look for a parameter with that exact path. Otherwise, the Houdini searches relative to the current node path. For each occurrence of .. in the path, Houdini will move up one node from the current node location.

```>>> node = hou.node("/obj").createNode("geo")
>>> node.path()
'/obj/geo1'
>>> hou.parmTuple("/obj/geo1/t")
<hou.ParmTuple t in /obj/geo1>
>>> hou.parmTuple("/obj/geo1/t")[0]
<hou.Parm tx in /obj/geo1>
>>> hou.parm("/obj/geo1/tx")
<hou.Parm tx in /obj/geo1>
>>> hou.setPwd(node)
>>> hou.parm("t")
<hou.Parm tx in /obj/geo1>
``` 
<br />
  
### hou.setPwd
Make the given node Houdini’s current node. This function is equivalent to hou.cd(node.path()).

setPwd(node)

This function will raise hou.ObjectWasDeleted if the parameter refers to a node that no longer exists in Houdini.

This function will raise hou.NotAvailable if you call it from mplay.
<br />
<br /> 
### addattrib
Adds an attribute to a geometry.

If you know the class of attribute you want to add ahead of time, using [adddetailattrib](http://127.0.0.1:4364/vex/functions/adddetailattrib.html), [addprimattrib](http://127.0.0.1:4364/vex/functions/addprimattrib.html), [addpointattrib](http://127.0.0.1:4364/vex/functions/addpointattrib.html), or [addvertexattrib](http://127.0.0.1:4364/vex/functions/addvertexattrib.html) may be faster.

`int  addattrib(int geohandle, string attribclass, string name, <type>defvalue)`

`int  addattrib(int geohandle, string attribclass, string name, <type>defvalue[])`

Show/hide arguments
geohandle

A handle to the geometry to write to. Currently the only valid value is 0 or [geoself](http://127.0.0.1:4364/vex/functions/geoself.html), which means the current geometry in a node. (This argument may be used in the future to allow writing to other geometries.)

attribclass

One of "detail" (or "global"), "point", "prim", or "vertex".

You can also use "primgroup", "pointgroup" or "vertexgroup" to [read from groups](http://127.0.0.1:4364/vex/groups.html).

name

The name of the attribute to create.

defvalue

The default value for the attribute and determines the type of attribute to create. String and array attributes cannot have defaults, so only the type is used in those cases.

Returns

geohandle on success, or -1 on failure.

If an attribute of the same name already exists, the function will try to convert it to the new type.
<br />
<br /> 
### hou.attribType 
Enumeration of geometry attribute types.

Note that global attributes are also known as detail attributes.

The type of data (e.g. int, float, string) is called the attribute data type, can correspond to [hou.attribData](http://127.0.0.1:4364/hom/hou/attribData.html).

See [hou.Geometry.addAttrib()](http://127.0.0.1:4364/hom/hou/Geometry.html#addAttrib) and [hou.Attrib](http://127.0.0.1:4364/hom/hou/Attrib.html) for more information.

VALUES
hou.attribType.Point

hou.attribType.Prim

hou.attribType.Vertex

hou.attribType.Global