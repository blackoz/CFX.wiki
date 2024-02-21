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
<br />
  
### hou.setPwd
Make the given node Houdini’s current node. This function is equivalent to hou.cd(node.path()).

setPwd(node)

This function will raise hou.ObjectWasDeleted if the parameter refers to a node that no longer exists in Houdini.

This function will raise hou.NotAvailable if you call it from mplay.
<br />
<br /> 