https://www.sidefx.com/docs/houdini/commands/index.html

`help` hscript in textport  
`exhelp` expression  
`help opparm`  
`exhelp ch`
`if(expression, true_value, false_value)`
// return string value.  
`ifs(expression, true_value, false_value)`
`ifs($F<10, "yes", "no")`  

//hscript
```
if ($F--1) then
   echo Frame One
else echo Not Frame One
endif
```
`\`substr(chs("shop_materialpath"), 5, 5)\``   
`ifs (strlen(chs("shop_materialpath"))>0, "True", "False")` 
`strreplace(chs("shop_materialpath"), "/", "_")`  
`strmatch("*shop* *mat*", chs("shop_materialpath"))`   
`strcasematch("*shop* *mat*", chs("shop_materialpath"))`    
`\`padzero(5, $F) 

`centroid(opinputpath(".", 0), D_X)` // get x componet centroid from the node on first input from current node    
`bbox(opinputpath(".", 0), D_XMIN)` // get x min value on bounding box  
`bbox(opinputpath(".", 0), D_YMIN)` // get y min vlaue on bounding box  
`rand(@ptnum)` // random value on each ptnum  
`nprims(opinputpath(".", 0))` // prim number from the first input node on current node.  
`npoints(opinputpath(".", 0))` // point number from the first input node on current node.  
`npoints("../box1")` // point number from given path.
`distance(1, 1, 1, 0, 5, 8)` // distnace between two vectors
`distance((1, 1, 1), (0, 5, 8))` // same thing as above
`length(1, 4, 8)` //vector length
```python
`pythonexprs("hou.applicationVersionString()")
``` // string houdini python
`pythonexprf("hou.time()")` // float houdini python
`point("../attribcreate1/", @ptnum, foo, 2)` // reference point attribute from another node.
