how to make absolute path or relative path.  
ch expression  
https://www.sidefx.com/docs/houdini/expressions/ch.html  
chsop chennel string operator.  
on the channel  
and   
ch("tx")>1&&ch("tz")<10  
or  
ch("tx")>1||ch("tz")<10  
  
same channel on upper level.  
ch("../"+$CH)    

$F integer frame number  
$FF float frame number  
$FPS frame number  
$T time  
$FEND  frame end  
$FREND   
$FSTART frame start  
$FRSTART frame  
`$HIP` folder path  
`$HIPEFILE` full path name with filename  
`$HIPNAME` file name  
`$OS` name of current node  
../shopnet1/`$OS` // please make sure you have backtick all the time on constant variable.  
  
on attribute create for instance.  
$PT point number on the other node. (this is array date, so it won't work on single value like uniform scale.)  
$VTX vertex num  
$PR prim number  
$CEX centroid x value  
$BBX mininum boudning box  
$BBX2 maxinum boudning box  
$BBY bounding box  
  
on attibute create, Name:foo, and you want to use the name on the other node. and $FOO would not work, you need to check on `Local Variable`, which make it varmap.  
  
HSCRIPT  
https://www.sidefx.com/docs/houdini/commands/opparm.html  
[] mean optional  
opparm [-q]  
// list all parameter name inside transform1 node.  
opparm -l /obj/geo1/transform1 *  
// list all parameter that includes x.  
opparm -l  /obj/geo1/transform1/* *x  
// list all parameter label  inside transform1 node.  
opparm -L /obj/geo1/gransform1/* *x *y  
// return value of the parameters  
opparm -d /obj/geo1/transform1/ *x  
// make hscript that return parameter value  
opparm -d -x /obj/geo1/transform1/ *x  
// return the value of parameter that has expression. -d does not return the value of expression.  
opparm -d /obj/geo1/transform1/ -v *x  
opparm -d /obj/geo1/transform1/ -v scale  
opparm -d /obj/geo1/transform1/ scale  
// clear hscript  
clear  
// set the value on the parameter that has reference and also change the parameter value referenced from.   
`opparm -r /obj/geo1/transform1 ty 5`  
// set the value with pending.  
`opparm /obj/geo1/transform1 -v -p ty 5`  
// set the value with instantly  
`opparm /obj/geo1/transform1 -v -i ty 5`  






