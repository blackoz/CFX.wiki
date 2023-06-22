```python
float fArry[] = {2.5, 1.6, 0.4};
string sArray[] = {"A", "B", "c", "D"};
vector vArray[] = {{0,1,2}, {3,4,5}};
```

`//when you use variable inside of array.`
`float fval = 2.5;`
`string sval = "A";`
`vector vval = {0,1,2};`

`float fArray[] = array(fval, 1.6, 9.3);`
`string sArray[] = array(sval, "B", "C", "D");`
`vector vArray[] = array(vval, {2,4,5});`

`//creating arry attribute`
`f[]@fvals = fArray;`
`s[]@svals = sArray;`
`v[]@vvals = vArray;`

`// creating detail attribute`
`setdetailattrib(0, "fvals" + itoa(0), fArray);`
`setdetailattrib(0, "svals" + itoa(0), sArray);`
`setdetailattrib(0, "vvals" + itoa(0), vArray);`

`// pick up the value from index`
`float values[] = {1, -2, 3, -4};`
`int index = chi("index");`
`@p.x = values[index];`

`// add item to Array`
`float values[];`

`push(values, 3.5);`
`push(values, 1.9);`

`flaot val = 8.4;`
`push(values, val);`
`f[]@values = values;`

`// add value on array with setattrib.`
`float values[] = {1.4, 5.3, 6.3};`
`f[]@values = values;`
`setdetailattrib(0, "values", 3.6, "append");`

`// remove Item from Array`
`float values[] = {1.4, 5.3, 6.3, 5.3, 1.3};`
`removevalue(values, 5.3);`
`f[]@vals = values;`
`{1.4, 6.3, 5.3, 1.3} // only delete first item.`

`float values[] = {1.4, 5.3, 6.3, 5.3, 1.3};`
`removeindex(values, 2);`
`f[]@vals = values;`

`// misc array function`
`float values[] = {1.4, 5.3, 6.3, 5.3, 1.3};`
`vector vval = {1, 4, 5};`
`//float values2[] = values; // copy array from array variable.`
`float values2[] = set(vval); //convert int vector to float array.`
`f[]@vals = values2;`

`// size of array`
`float values[] = {1.4, 5.3, 6.3, 5.3, 1.3};`
`int arrlen = len(values);`
`i@len = arrlen;`






