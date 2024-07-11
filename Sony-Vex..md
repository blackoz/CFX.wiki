```c++
// snap point to surface
int posprim;
vector param_uv;
float maxdist = 10;
float dist = xyzdist(1,@P,posprim,param_uv,maxdist);
vector pos = primuv(1,"P",posprim,param_uv);
@P = pos;


// create roots group
@group_base_roots = vertexprimindex(0, @vtxnum)==0;

//disable collision with setting roots group.
i@disableexternal=1;
i@disableself=1;

// change sticky note color on python node.
node = hou.pwd()
geo = node.geometry()

# Add code to modify contents of geo.
# Use drop down menu to select examples.
# Get default Houdini OOTB colors for Sticky Notes, Text, and Network Boxes

print(hou.defaultColor(hou.colorItemType.StickyNote))
# <hou.Color r=1, g=0.969, b=0.522>
print(hou.defaultColor(hou.colorItemType.StickyNoteText))
# <hou.Color r=0, g=0, b=0>
print(hou.defaultColor(hou.colorItemType.NetworkBox))
# <hou.Color r=0.52, g=0.52, b=0.52>

# Set custom default colors for Houdini Sticky Notes and Network Boxes
# Sticky Notes set to white
hou.setDefaultColor(hou.colorItemType.StickyNote, hou.Color(1.0, 1.0, 1.0))
# Sticky Notes Text default retained as black; uncomment to customize
hou.setDefaultColor(hou.colorItemType.StickyNoteText, hou.Color(1, 1, 0.0))
# Network Boxes set to black
hou.setDefaultColor(hou.colorItemType.NetworkBox, hou.Color(0.0, 0.0, 0.0))

// getting delta
v@delta = point(1, "P", @ptnum)-@P;
```