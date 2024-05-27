creating spiral
```c++
// creating spiral.
//int pt = addpoint(0, set(0, 0, 0));
//setpointattrib(0, "pt", pt, pt);


float angle = chf("angle") * $PI;
float steplen = chf("len");

for (int i=0; i<chi("num"); i++){
    float x = cos(i*angle);
    float y = i * 0.1;
    float z = sin(i*angle);
    
    vector pos = set(x, y, z) * steplen;
    
    int pt = addpoint(0, pos);
}
```
create polygon with provided points
```python
float ang =chf("ang")*$PI * 2.0;
int pt1 = addpoint(0, set(cos(ang), 0.0, sin(ang)));
int pt2 = addpoint(0, set(cos(ang+radians(120.0)), 0.0, sin(ang+radians(120.0))));
int pt3 = addpoint(0, set(cos(ang+radians(240.0)), 0.0, sin(ang+radians(240.0))));
//https://www.sidefx.com/docs/houdini/vex/functions/addprim.html
//add closed polygon
int poly = addprim(0, "poly", pt1, pt2, pt3);
// add open polygon
int polyline = addprim(0, "polyline", pt1, pt2, pt3, pt1);
```