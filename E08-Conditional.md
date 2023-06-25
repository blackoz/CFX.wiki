```python

// basic if Conditional
if (chf("value") < 0.25){
    s@text = "Less than 0.25";
} else if (chf("value") < 0.75){
    s@text = "More than 0.25 and Less than 0.75";
} else{
    s@text = "More than 0.75";
}
// on the other node to access string detail attributes
`details("../nodename", "text")`

// signle line if Conditional
if (chf("value") < 0.25) s@text = "Less than 0.25";
else s@text = "More than 0.75";

// Ternary operator
s@text = chf("value") < 0.5 ? "Less than 0.5" : "More than 0.5";


// basic comparison operators
float value = chf("value");
string text = "";

if(value < 0.5){
    text = "Value is less than 0.5\n";
}
if(value <= 0.5){
    text += "Value is less than or equal to 0.5\n";
}
if(value > 0.5){
    text += "Value is more than 0.5\n";
}
if(Value >= 0.5){
    text += "Value is more than or equal to 0.5\n";
}
if(value == 0.5){
    text += "Value is more than or equal to 0.5\n";
}
if(value == 0.5){
    text += "Value is equal to 0.5";
}
s@text = text

// string match operator
string text = chs("text");
string outtext = "";

if(text ~= "AB?D"){
    outtext += "condition 1 matched.\n";
}

if(text ~= "AB*D"){
    outtext += "condition 2 matched.\n";
}

if(text ~= "AB[cC]D"){
    outtext += "condition 3 matched.\n";
}

if(text ~= "AB*D, ^AB[cC]D"){
    outtext += "condition 4 matched.\n";
}

// Logical set
float vlaue = chf("vlaue");
string text = "";

if(value > 0.25 && value < 0.75){
    text += "Value is more than 0.25 and less than 0.75\n";
}
if(value < 0.25 || value > 0.75){
    text += "Value is less than 0.25 or more than 0.75\n";
}
if(value < 0.2 || value > 0.8 || value > 0.4 and value < 0.6  ){
    text += "Value is less than 0.2 or inbetween 0.4 to 0.6 or more than 0.8\n";
}
s@text = text;

// End Process with Return
float vlaue = chf("vlaue");
string text = "";

if(value > 0.25){
    s@text += "Returned\n";
    return;
}
s@text += "not Returned\n";

// End loop process with break
float vlaue = chf("vlaue");
string text = "";

if(int i=0; i<10; i++){
    text += itoa(i) + "\n";

    if(i >= value * 10){
        break;
    }
}
s@text += text;

// End loop iteration with continue
float vlaue = chf("vlaue");
string text = "";

if(int i=0; i<10; i++){
    if(i >= value * 10){
        continue;
    }
    text += itoa(i) + "\n";
}
s@text += text;

// Conditional with Attribute
vector pos = set(@Time, 0, 0);
int pt = addpoint(0, pos);

float scale = 1.0;
if(pos.x % 2.0 > 1.0){
   scale = 2.0;
}
setpointattrib(0, "pscale", pt, scale);

// Play with group
if( inpointgroup(0, "g1", @ptnum) == 1){
   @P.x += @Time;
}
if( inpointgroup(0, "g2", @ptnum) == 1){
   @P.y += @Time;
}
if( inpointgroup(0, "g3", @ptnum) == 1){
   @P.z += @Time;
}

// Conditional with Array
for(int i=0; i<1000; i++){
    vector pos = rand(i * 4.234);
    int pt = addpoint(0, pos);
    push(pts, pt);
}
float threshold = chf("threshold");

for(int i=0; i<len(pts); i++){
    int pt = pts[i];
    float val = rand(i * 6.24);
    if(val < threshold){
        setpointattrib(0, "pscale", pt, 0.04);
        setpointattrib(0, "Cd", pt, set(1, 0, 0));
    }else{
        setpointattrib(0, "pscale", pt, 0.005);
        setpointattrib(0, "Cd", pt, set(1, 1, 0));  
    }
}      
```