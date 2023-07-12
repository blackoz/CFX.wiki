```python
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