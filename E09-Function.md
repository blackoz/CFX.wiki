//Function type
https://www.sidefx.com/docs/houdini/vex/contexts/cvex.html
https://www.sidefx.com/docs/houdini/vex/lang.html
https://www.sidefx.com/docs/houdini/vex/functions/index.html


https://www.sidefx.com/docs/houdini/vex/functions/append.html
//&array mean this variable will have output.
void  append(string &array, string value)

Appends the second string to the first.

void  append(<type>&array[], <type>value)

Appends the given value to the end of the array. Increases the size of array by 1. This is the same as [push(array, value)](https://www.sidefx.com/docs/houdini/vex/functions/push.html).

void  append(<type>&array[], <type>values[])

Concatenates the values from the values array to the end of array. Increases the size of array by len(values). This is the same as [push(array, values)](https://www.sidefx.com/docs/houdini/vex/functions/push.html).

```python

// Void function
int values[] = array();
for(int i=0; i<100; i++){
    append(values, i);
}
i[]@values = values;
```

// Return function
```python
int values[] = array();
for(int i=0; i<100; i++){
    append(values, i);
}
i@values = len(values);
```
*len VEX function**
Returns the length of an array.

```python
int  len(<vector>v)

int  len(<matrix>m)

int  len(<type>array[])

int  len(string s)

int  len(dict d)

Returns the number of items/components in the given object. For an array, this is the number of items in the array. For a matrix or vector, this is the number of components.

For a string, this returns the number of bytes (not characters).

For a dictionary, this returns the number of keys in the dictionary.

Don’t confuse this function with [length](https://www.sidefx.com/docs/houdini/vex/functions/length.html), which returns the magnitude of a vector.

EXAMPLES
len("hello") == 5;
len({ {1,0,0}, {0,1,0}, {0,0,1} }) == 9;
len({0, 10, 20, 30}) == 4;
```

# exercise nearpoint
https://www.sidefx.com/docs/houdini/vex/functions/nearpoint.html
```python
/ single point
vector pos = point(1, "P", 0);
int npt = nearpoint(0, pos);
i@npt = npt;
setpointattrib(0, "Cd", npt, set(1, 0, 0));

/ near point with group filter
vector pos = point(1, "P", 0);
int npt = nearpoint(0, "@P.x>" + itoa(@ptnum), pos, chf("dist"));
i@npt = npt;
setpointattrib(0, "Cd", npt, set(1, 0, 0));
```
# exercise intersect
[intersect](https://www.sidefx.com/docs/houdini/vex/functions/intersect.html)
```python
vector p;
float u, v;
int inter = intersect(1, @P, set(0, -10, 0), p, u, v);
@P = p;
i@inter = inter;
```

# User defined function
```python
void spiralPos(float ang, rad; vector pos){
    vector newpos = pos + set(cos(ang), 0, sin(ang)) * rad;
    int pt = addpoint(0, newpos);
}

vector pos = point(1, "P", 0);
for(int i=0; i<100; i++){
    spiralPos($PI * chf("ang") * i, i * chf("rad"), pos);
}
```

# User defined ruturn function
```python
function vector spiralPos(float ang, rad; vector pos){
    float val = ang % ($PI * 2)
    if(val < $PI){
        vector newpos = pos + set(cos(ang), 0, sin(ang)) * rad;
        return newpos;
    }else{
        vector newpos = pos - set(cos(ang), 0, sin(ang)) * rad;
        return newpos;
    }
}

vector pos = point(1, "P", 0);
for(int i=0; i<100; i++){
    vector npos = spiralPos($PI * chf("ang") * i, i * chf("rad"), pos);
    int pt = addpoint(0, npos);
}
```
# Declare output parameter
```python
// to write data onto parameter, use export syntax.
void spiralPos(float ang, rad; vector pos; export vector spos){
    vector newpos = pos + set(cos(ang), 0, sin(ang)) * rad;
    int pt = addpoint(0, newpos);
}

vector pos = point(1, "P", 0);
for(int i=0; i<100; i++){
    // declare variable to put the data on the parameter.
    vector spos;
    spiralPos($PI * chf("ang") * i, i * chf("rad"), pos, spos);
    int pt = addpoint(0, spos);
}
```
# import preinstalled functions
```python
#include "groom.h"
adjustPrimLength(0, @primnum, @perimeter, min(@perimeter, chf("length")));
```
# import user defined functions
```python
#include "$HIP/include/spiral.h"

vector pos = point(1, "P", 0);
for(int i=0; i<100; i++){
    // spiralPos is the user defined function
    vector npos = spiralPos($PI * chf("ang") * i, i * chf("rad"), pos);
    int pt = addpoint(0, npos);
```