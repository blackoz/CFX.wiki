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