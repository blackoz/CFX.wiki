### Declare Quaternion
```python
float angle = radians(chf("ang"));
vector axis = normalize(chv("axis"));
vector4 val = quaternion(angle, axis);

p@Val = val;
```

### Rotate with Quaternion
```python
float angle = radians(chf("ang"));
vector axis = normalize(chv("axis"));
v@axis = axis;
vector4 rotQuat = quaternion(angle, axis);

@N = qrotate(rotQuat, @N);
```

### Rotate Object
#### Rotate Object based on the axis from second input
```python
float angle = radians(chf("ang"));
vector axis = normalize(point(1, "P", 1));
v@axis = axis;
vector4 rotQuat = quaternion(angle, axis);

@P = qrotate(rotQuat, @P);
```