```python
matrix2 mat = set(1,2,3,4);
2@mat = mat;

matrix3 mat = set(1,2,3,4,5,6,7,8,9);
3@mat = mat;

// with set function, you can use variable inside same as vector
matrix4 mat1 = set(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 ,16);
4@mat1 = mat1;

// with curly bracket, you can not use variable insiede.
matrix4 mat2 = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 ,16};
4@mat2 = mat2;

matrix4 mat3 = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}, {13, 14, 15 ,16}};
4@mat3 = mat3;

// you can use variable inside set.
matrix4 mat4 = set{set{1, 2, 3, 4}, set{5, 6, 7, 8}, set{9, 10, 11, 12}, set{13, 14, 15 ,16}};
4@mat4 = mat4;

# inden matrix
//it only can be used on sqaure matrix.
matrix mat = ident();
4@mat = mat;
//determinant can check out the matrix has invert matrix.
M*M(invert) = I(ident)

float det = determinant(mat);
f@det = det;
// if det return 0.0, and there is no inverse mat for the mat.
// to create inverse mat
matrix imat = invert(mat);
// to check out if the inverse the mat work fine or not.
matrix checkoutmat = mat * imat; // result need to be ident, otherwise inverse mat does not work.
4@checkoutmat = checkoutmat;

# transpose matrix
Mt // change position from row to col.
At*Bt = (B*A)t
4@tmat = transpose(mat);

# multiplication with scalar
matrix * scalar
matrix * matrix
matrix * vector

mat = mat*chf("scalar");

// mat3 and mat4 are different. mul order matters.
matrix mat3 = mat1 * mat2;
matrix mat4 = mat2 * mat1;
// but mul order with ident does not matter.
// you can use variable inside set.
matrix mat1 = set{set{1, 2, 3, 4}, set{5, 6, 7, 8}, set{9, 10, 11, 12}, set{13, 14, 15 ,16}};
matrix mat2 = ident();
4@mat3 = mat1*mat2;
4@mat4 = mat2*mat1; // result same

matrix mat1 = set{set{1, 2, 3, 4}, set{5, 6, 7, 8}, set{9, 10, 11, 12}, set{13, 14, 15 ,16}};
matrix mat2 = set{set{1, 2, 3, 4}, set{5, 6, 7, 8}, set{9, 10, 11, 12}, set{13, 14, 15 ,16}};
matrix mat3 = transpose(mat1) * transpose(mat2);
matrix mat4 = transpose(mat2 * mat1); // same result

4@mat3 = mat3;
4@mat4 = mat4;

 // when you multiply vector and mat, vector need to come left and mat right side in houdini as a rule.
// you can multiply vec3 to mat4 in houdini.
matrix mat = set{set{1, 2, 3, 4}, set{5, 6, 7, 8}, set{9, 10, 11, 12}, set{13, 14, 15 ,16}};
vector v = set(1,2,3);
vector v1 = v*mat;
vector v2 = mat*v;
v@v1 = v1;
v@v2 = v2;


# translate matrix
[t]  = |  1       0       0       0 | = translation matrix
       |  0       1       0       0 |
       |  0       0       1       0 |
       |  tx      ty      tz      1 |
vector move = chv("move");
matrix mat = ident();
translate(mat, move);
@P = @P * mat;

# scale matrix
[s]  = |  sx     0        0       0 | = scale matrix
       |  0      sy       0       0 |
       |  0      0        sz      0 |
       |  0      0        0       1 |

vector scale = chv("scale");
matrix mat = ident();
scale(mat, scale);
@P = @P * scale; //mat;

# rotate matrix
[rx] = |  1       0       0       0 | = rotate X matrix
       |  0       cos(x)  sin(x)  0 |
       |  0      -sin(x)  cos(x)  0 |
       |  0       0       0       1 |




[ry] = |  cos(y)  0      -sin(y)  0 | = rotate Y matrix
       |  0       1       0       0 |
       |  sin(y)  0       cos(y)  0 |
       |  0       0       0       1 |




[rz] = |  cos(z)  sin(z)  0       0 | = rotate Z matrix
       | -sin(z)  cos(z)  0       0 |
       |  0       0       1       0 |
       |  0       0       0       1 |


vector axis = normalize(point(1, "P", 1));
float ang = radians(chf("angle"));

matrix mat = ident();
rotate(mat, ang, axis);
@P *= mat;

# combine transformation matrices
matrix mat = ident();

float ang = radians(chf("angle"));
vector axis = set(0, 1, 0);
vector move = set(chf("move"), 0, 0);
vector scale = set(chf("scale"), 1, 1);

translate(mat, move);
scale(mat, scale);
rotate(mat, agn, axis);

@P *= mat;

# maketransform 

float ang = chf("angle");
vector rot = set(0, ang, 0);
vector move = set(chf("move"), 0, 0);
vector scale = set(chf("scale"), 1, 1);

int trs = chi("trs");
int xyz = chi("xyz");
matrix mat = maketransform(trs, xyz, move, rot, scale);
@P *= mat;

# cracktransform
// create another attrib wrangle to compare the values from previous example(maketransform).
int trs = chi("trs");
int xyz = chi("xyz");

vector t, r, s;
cracktransform(trs, xyz, set(0,0,0), 4@mat, t, r, s); // in order to use this function, you need to know trs and xyz order, otherwise, you can not use this.

v@t = t;
v@r = r;
v@s = s;

# basic transformation
float rad = chf("rad");
flaot ang = radians(chf("angle"));

flaot size = cos(ang * 4);
size = fit(size, -1, 1, 1.0, 3.0);
matrix mat = ident();
translate(mat, set(0.5, 0, 0));
scale(mat, set(size, 1, 1));
translate(mat, set(rad, 0, 0));
rotate(mat, ang, set(0, 0, 1));
@P *= mat;

```



















