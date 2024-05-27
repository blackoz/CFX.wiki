creating spiral
```C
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
```C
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
creating cone
```C
float rad = chf("rad");
float height = chf("height");
int num = chi("num");
int pts[] = array();
for(int i=0; i<num; i++){
    float ang = $PI * 2.0 / num * i;
    int pt = addpoint(0, set(cos(ang), 0.0, sin(ang))*rad);
    append(pts, pt);
}
i[]@pts = pts;

int cpt = addpoint(0, set(0, height, 0));

for(int i=0; i<len(pts); i++){
    int pt1 = pts[i];
    int pt2 = pts[i+1 % len(pts)];
    
    int tri = addprim(0, "poly", cpt, pt1, pt2);
}
```
polyline
```C
int pt1 = addpoint(0, set(-1.0, chf("h1"), 0.0));
int pt2 = addpoint(0, set(1.0, chf("h2"), 0.0));

int polyline = addprim(0, "polyline", pt1, pt2);
```
spiral line
```C
float angle = chf("angle") * $PI;
float steplen = chf("len");
float height = chf("height");
int num = chi("num");
//create prim first and add vertex right after creating points
//int spiralcrv = addprim(0, "polyline");
int pts[] = array();
for (int i=0; i<num; i++){
    float x = cos(angle*i/num);
    float y = height*i/num;
    float z = sin(angle*i/num);
    
    vector pos = set(x, y, z) * steplen;
    
    int pt = addpoint(0, pos);
    //addvertex(0, spiralcrv, pt); 
    append(pts, pt);
}
int spiralcrv = addprim(0, "polyline", pts);
```
remove points
```C
f@rad = chf("d");
f@len = length(@P);
if (@len < @rad){
    removepoint(0, @ptnum);
}
```
remove prim
```C
f@rad = chf("d");
f@len = length(@P);
if (@len < @rad){
    int removepts = 1;
    removeprim(0, @primnum, removepts);
}
```
making window from cube
```C
int pts[] = primpoints(0, @primnum);
i[]@pts = pts;
int npts[] = array();
for(int i=0; i<len(pts); i++){
    int pt = pts[i];
    vector pos = point(0, "P", pt);
    vector dir = (pos - @P) * chf("size");
    
    vector newpos = @P + dir;
    int newpt = addpoint(0, newpos);
    append(npts, newpt);
}
for(int i=0; i<len(pts); i++){
    int pt1 = pts[i];
    int pt2 = pts[(i+1) % len(pts)];
    int pt3 = npts[(i+1) % len(pts)];
    int pt4 = npts[i];
    
    int poly = addprim(0, "poly", pt1, pt2, pt3, pt4);
}
removeprim(0, @primnum, 1);
```
list prims constaining the points
```C
int prims[] = pointprims(0, @ptnum);

i[]@prims = prims;

int pts[] = array();
for(int i=0; i<len(prims); i++){
    int prim = prims[i];
    vector pos = prim(0, "P", prim);
    
    int pt = addpoint(0, pos);
    append(pts, pt);
    
    removeprim(0, prim, 1);
}

for(int i=0; i<len(prims); i++){
    int pt1 = pts[i];
    int pt2 = pts[(i+1)%len(prims)];
    int pt3 = @ptnum;
    int poly = addprim(0, "poly", pt1, pt2, pt3);
}
```