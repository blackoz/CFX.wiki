```python
// declaring variable on the node.
string val1 = "Hello Houdidni";
string val2 = 'Cia Houdini';
// access from the other node
`details("../declare", "val1")`
```


# python escape characters
\' | Single Quote | Try it »
-- | -- | --
\\ | Backslash | Try it »
\n | New Line | Try it »
\r | Carriage Return | Try it »
\t | Tab | Try it »
\b | Backspace | Try it »
\f | Form Feed |  
\ooo | Octal value | Try it »
\xhh | Hex value |


# detail expression function
Returns the value of a detail attribute.

`detail(surface_node, attrib_name, attrib_index)`

>Tip
>
>This expression may not work if surface_node is the currently cooking node. Try specifying an upstream node.

This can also be used to read the value of a detail intrinsic by specifying "intrinsic:name_of_intrinsic" instead of an attribute name.

Components of dictionary attributes can be resolved using ., for example "param.key" will return the value of key in the dictionary attribute param.

EXAMPLES
`detail("/obj/geo1/attribpromote1", "area", 0)`
Returns the total area of the geometry, if the geometry had first been measured and then AttribPromote had promoted the area primitive attribute to a detail attribute with Sum as the promotion method.

# details expression function
Returns the string value of a detail attribute.

`details(surface_node, attribute)`

This can also be used to read the value of a detail intrinsic by specifying "intrinsic:name_of_intrinsic" instead of an attribute name.

Components of dictionary attributes can be resolved using ., for example "param.key" will return the value of key in the dictionary attribute param.

EXAMPLES
`details("/obj/geo1/attribcreate1", "varmap")`
Returns the currently bound index attribute’s value.
