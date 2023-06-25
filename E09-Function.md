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
i[]@values = values;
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