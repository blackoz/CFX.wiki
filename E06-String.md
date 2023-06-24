```python
// declaring variable on the node.
string val1 = "Hello Houdidni";
string val2 = 'Cia Houdini';
// access from the other node
`details("../declare", "val1")`

int ival = 40;
float fval = 50.4;
vector vval = set(1,2,3);
string sval = "hours";

string val1 = itoa(ival);
string val2 = sprintf("%f", fval); // 32bit, in order to convert 64bit precision, go to bindings and VEX precision=>64bit.
string val3 = sprintf("%f__%f__%s", vval, fval, sval)

s@val = val1;
s@val2 = val2;
s@val3 = val3;

// concaternate strings
string val1 = "Hello";
string val2 = "Houdini";

string val = val1 + val2 + "," + val1;
s@val = val;

// string access, it's similar to array
string val = "Hello Houdini";

stirng val1 = val[6];
string val2 = val[6:9];

s@val1 = val1;
s@val2 = val2;

string vals[] = {"A", "B", "C", "D", "E"};

string joinval = join(vals, ",");
s@val1 = joinval;

int val1index = find(joinval, "B");
i@val1index = val1index;

int val2index = find(vals, "B");
i@val2index = val2index;

string splitval[] = split(joinval, ",");
s[]@splitval = splitval;

i@val2len = len(vals);
```


# python escape characters
\' | Single Quote | 
-- | -- | 
\\ | Backslash | 
\n | New Line | 
\r | Carriage Return | 
\t | Tab | 
\b | Backspace | 
\f | Form Feed |  
\ooo | Octal value | 
\xhh | Hex value |

# printf VEX function
Prints values to the console which started the VEX program.
void  printf(string format, ...)

The format string is a simpler version of the C printf format string. When a % symbol is found in the string, an argument will be printed out in a format specified by the characters following the % symbol. The conversion of the argument is specified by a single letter: g, f, s, d, x, c, p.

You can prefix the format option with an optional prefix characters to control the formatting of the output. The general form of a prefix is [flags][width][.precision][format], where Flags can be:

* -: The result will be left justified in the field

* +: A numeric value will be prefixed with either + for positive values. A non-standard behavior of this flag is that string arguments will be quoted when the + flag is set.

* 0: For numeric values, leading zeros are used to pad the field.

Width

The width can be specified by one or more decimal digits. Alternately, if an asterisk (*) is given, the width will be taken from the next value in the printf argument list.

Precision

The precision can be specified by one or more decimal digits. Alternately, if an asterisk (*) is given, the width will be taken from the next value in the printf argument list.

The different format characters supported are
```python
%g, %p, %c

Print an integer float, vector, vector4, matrix3, matrix or string in “general” form.

%f, %e, %E

Print a float, vector, vector4, matrix3 or matrix in floating point form.

%s

Print a string.

%d, %i

Print an integer variable in decimal.

%x, %X

Print an integer variable in hexidecimal. The value will be prefixed with “0x” (i.e. 0×42).

%o

Print an integer variable in octal.

%%

Print a percent sign (%).

EXAMPLES

printf("P = %g, dot(N, P) = %g, %d = %x\n", P, dot(N, P), ptnum, ptnum);
printf("RGB = {%g,%g,%g}\n", clr.r, clr.g, clr.b);
printf("P = %20s\n", "20 chars");
printf("%-+20s\n", "Left justified and quoted");
printf("%+08.3g\n", velocity);
printf("%*.*g\n", width, precision, value);
Cf = texture(sprintf("/maps/map%d.rat", i));
Cf = texture(sprintf("/maps/map%04d.rat", i));
```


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
