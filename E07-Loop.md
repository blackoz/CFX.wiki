```python
int num = chi("num");

for(int i=0; i<num; i++){
    int pt = addpoint(0, set(i,0,0));
}

// and test with copytopoint with sphere.

for(int=0;, i<npoints(0); i++){
    vector col = rand(i + chf("seed"));
   setpointattrib(0, "Cd", i, col);
}

// create helix
int num = chi("num");
float angratio = chf("angratio");
float heightratio = chf("heightratio");

for(int i=0; i<num; i++){
   float x = cos(i + $PI * angratio);
   float z = sin(i + $PI * angratio);
   vector pos = set(x, i = heightratio, z);
   int pt = addpoint(0, pos);
}
// you can create curves as well by using add node.

// while
int num = chi("num");
int i=0;

while(i < num){
    int pt = addpoint(0, set(1, 0, 0));
    i++;
}

// do while
int num = chi("num");
int i=0;

do{
    int pt = addpoint(0, set(1, 0, 0));
    i++;
}while(i < num);    

// creating helix
float totalang = $PI * chf("totalang")
float angratio = chf("angratio");
float heightratio = chf("heightratio");

float currentang = 0.0;
float currentheight = 0.0;
while(currentang < totalang){
    float x = cos(currentang);
    float z = sin(currentang);
    float y = currentheight;
    vector pos = set(x, y, z);
    int pt = addpoint(0, pos);

    currentheight += heightratio;
    currentang += $PI * angratio;
}


// for loop
int num = chi("num");
int values[] = array();
for(int i=0; i<num; i++){
   push(values, i);
}
i[]@values = values;

// access with for eachloop, if you only need each value on each variable, and each loop works fine.
int values[] = i[]@values;
foreach(int val; values){
   int pt = addpoint(0, set(val, 0, 0));
}

// for loop for array with index number
int values[] = i[]@values;
for(int i=0; i<len(values); i++){
    int val=values[i];
    int pt = addpoint(0, set(val, 0, 0));
}

// for loop exercise
int num = int("num");
float angratio = chf("angratio");
float heightratio = chf("heightratio");
vector positions[] = array();
for(int i=0; i<num; i++){
    float x = cos($PI * angratio * i);
    float z = sin($PI * angratio * i);
    float y = i * heightratio;
    vector pos = set(x, y, z);
    push(positions, pos);
}

for(int i=0; i<len(positions)-1; i++){
    vector pos1 = positions[i];
    vector pos2 = positions[i+1];
    vector dir = pos2 - pos1;

    int pt = addpoint(0, pos1);
    setpointattrib(0, "N", pt, dir);
    setpointattrib(0, "up", pt, set(0, 1, 0));
}

// nested loop
int num1 = chi("num1");
int num2 = chi("num2");

for(int i=0; i<num1; i++){
    for(int n=0; n<num2; n++){
        int pt = addpoint(0, set(i, 0, n));
    }
}

// nested loop with helix
int num1 = chi("num1");
int num2 = chi("num2");
float angratio = chf("angratio");
float heightratio = chf("heightratio");

for(int i=0; i<num1; i++){
    for(int n=0; n<num2; n++){
        float stepang = $PI * 2 / num2;
        float x = cos($PI * angratio * i + stepang * n);
        float z = sin($PI * angratio * i + stepang * n);
        float y = i * heightratio;

        int pt = addpoint(0, set(x, y, z));
        setpointattrib(0, "id", pt, n);
    }
}



```

