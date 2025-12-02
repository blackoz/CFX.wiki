point blendshape.
@P = lerp($P, opinput1_P, @mask);

turn off value after start frame.
fit($FF, $FSTART, ($FSTART+10), 1, 0)


`vector pos1 = {0, 0, 0};`
`vector pos2 = {5, 0, 0};`

`// Get the current frame number and normalize it to a 0-1 range`
`// This will be our interpolation amount`
`float amount = fit($F, $FSTART, $FEND, 0, 1);`

`// Linearly interpolate between pos1 and pos2 based on the amount`
`v@P = lerp(pos1, pos2, amount);`


$F frame number
$FF frame nubmer with float
@Frame frame number

attribute create>local variable check on will crate local constant variable.

https://wiki.johnkunz.com/index.php?title=VEX_Attribute_Glossary

## What is VEX?  
VEX is a shading language similar to the [Renderman Shading Language (RSL)](https://renderman.pixar.com/resources/RenderMan_20/introductionToRSL.html).

It is a software interpreted language (execute instructions directly and freely, without previously compiling a program into machine-language instructions.) so provides the flexibility of scripting. However, it also has an implicitly SIMD evaluation approach.

SIMD is short for Single Instruction/Multiple Data[[1]](https://wiki.johnkunz.com/index.php?title=VEX_Attribute_Glossary#cite_note-1), meaning that your code (instruction) is executed over multiple data (vertices, points, primitives, pixels, voxels, etc).

VEX is the workhorse for geometry, volume and simulation processing in addition to shading and compositing.[[2]](https://wiki.johnkunz.com/index.php?title=VEX_Attribute_Glossary#cite_note-2)

## Global Variables
A list of variables available in wrangles. The type indicator isn't necessary, but included as a reminder.[3]
```C++
// Available in all SOP wrangles
f@Frame     //The current floating frame number, equivalent to the $FF Hscript variable  
f@Time      //The current time in seconds, equivalent to the $T Hscript variable  
i@SimFrame  //The integer simulation timestep number ($SF), only present in DOP contexts.  
f@SimTime   //The simulation time in seconds ($ST), only present in DOP contexts.  
f@TimeInc   //The timestep currently being used for simulation or playback.  

// Available in Attribute Wrangle (point, vertex, primitive and detail)  
v@P         //The position of the current element.  
i@ptnum     //The point number attached to the currently processed element.  
i@vtxnum    //The linear number of the currently processed vertex.  
i@primnum   //The primitive number attached to the currently processed element.  
i@elemnum   //The index number of the currently processed element.  
i@numpt     //The total number of points in the geometry.  
i@numvtx    //The number of vertices in the primitive of the currently processed element.  
i@numprim   //The total number of primitives in the geometry.  
i@numelem   //The total number of elements being processed.  

// Available in Volume Wrangle  
v@P                     //The position of the current voxel.  
f@density               //The value of the density field at the current voxel location.  
v@center                //The center of the current volume.  
v@dPdx, v@dPdy, v@dPdz  //These vectors store the change in P that occurs in the x, y, and z voxel indices.  
i@ix, i@iy, i@iz        //Voxel indices. For dense volumes (non-VDB) these range from 0 to resolution-1.  
i@resx, i@resy, i@resz  //The resolution of the current volume.  
```
## Common Geometry Attributes  
Houdini knows to cast these to the appropriate data type.  
```C++
// Int  
@id         // A unique number that remains the same throughout a simulation.  

// Float  
@pscale     // Particle radius size.  Uniform scale.  Set display particles as 'Discs' to visualize.  
@width      // Thickness of curves.  Enable 'Shade Open Curves In Viewport' on the object node to visualize.  
@Alpha      // Alpha transparency override.  The viewport uses this to set the alpha of OpenGL geometry.  
@Pw         // Spline weight.  

// Vector3  
@P          // Point position.  Used this to lay out points in 3D space.  
@Cd         // Diffuse color override.  The viewport uses this to color OpenGL geometry.  
@N          // Surface or curve normal.  Houdini will compute the normal if this attribute does not exist.  
@scale      // Vector scale.  Allows directional scaling or stretching (in one direction).  
@rest       // Used by procedural patterns and textures to stick on deforming and animated surfaces.  
@up         // Up vector.  The up direction for local space, typically (0, 1, 0).  
@uv         // UV texture coordinates for this point/vertex.  
@v          // Point velocity.  The direction and speed of movement in units per second.  
  
// Vector4  
@orient     // The local orientation of the point (represented as a quaternion).  
@rot        // Additional rotation to be applied after orient, N, and up attributes.  
  
// String  
@name       // A unique name identifying which primitives belong to which piece.  Also used to label volumes.  
@instance   // Path of an object node to be instanced at render time.  
```  
## Specifying VEX Data Types    
The following characters are used to cast to the corresponding data type.  
```C++  
float       f@name    // Floating point scalar values.  
vector2     u@name    // Two floating point values. Could be used to store 2D positions.  
vector3     v@name    // Three floating point values. Usually positions, directions, normals, UVW or colors.  
vector4     p@name    // Four floating point values. Usually rotation quaternions, or color and alpha (RGBA).  
int         i@name    // Integer values (VEX uses 32 bit integers).  
matrix2     2@name    // Four floating point values representing a 2D rotation matrix.  
matrix3     3@name    // Nine floating point values representing a 3D rotation matrix or 2D transform matrix.  
matrix      4@name    // Sixteen floating point values representing a 3D transform matrix.  
string      s@name    // A string of characters.  
```  
## Channel Shortcut Syntax    
This is used to hint at the data type of auto generated wrangle parameters.  
```C++  
ch('flt1');             // Float  
chf('flt2');            // Float  
chi('int');             // Integer  
chv('vecparm');         // Vector 3  
chp('quat');            // Vector 4 / Quaternion  
ch3('m3');              // 3x3 Matrix  
ch4('m4');              // 4x4 Matrix  
chs('str');             // String  
chramp('r', x);         // Spline Ramp  
vector(chramp('c', x)); // RGB Ramp  
```  
## DOP Vellum Point Attributes  
Vellum geometry is also considered particles, so all of POP Attributes listed above apply.  
```C++  
i@isgrain           // A value of 1 causes the particle to behave as grains, 0 behaves as cloth.  
f@attractionweight  // How much the particles will naturally stick together when close, zero disables clumping.  
f@friction          // How much to scale the static friction.  
f@dynamicfriction   // How much to scale the dynamic friction.  
f@inertia           // Resistance of a particle to rotational constraints. If zero, the particle won't rotate.  
v@v                 // Point velocity.  
p@w                 // (Hair or Wire) angular velocity.  
p@orient            // (Hair or Wire) orientations.  
i@stopped           // Used to pin points (0=free, 1=no motion, 2=no rotation, 3=no rotate or move).  
i@pintoanimation    // If 1, the pinned points' position will be updated to match the target point.  
i@gluetoanimation   // If 1, both the position and orientation will be updated  
s@target_path       // target path for any pins (when the Target parameter is set in Vellum Source)  
i@target_pt         // target point number for any pins (when the Target parameter is set in Vellum Source)  
f@targetweight      // Affect the strength of the pinned points using a 0..1 weighting value.  
i@weld              // Weld this point to a point number.  If there is an @id attribute, then to a point id.  
i@branchweld        // built by hair constraints when it is forced to split points for hair simulation.  
i@collisionweld     // generated on demand to provide a single weld to the detangle algorithm.  
f@breakthreshold    // The threshold for breaking welds and branch welds  
s@breaktype         // 'stretchstress', 'bendstress', 'stretchdistance', 'stretchratio', or 'bendangle'.  
  
// Collisions  
f@pscale            // Used to determine the thickness of cloth or radius of each particle.  
f@overlap_self      // Stores how much of the original pscale is overlapped.  
f@overlap_external  // Stores how much of the original pscale is overlapped.  
i@layer             // Indicates belonging to different layers of cloth. Higher numbers refer to higher layers.  
i@disableself       // A value of 0 means this point will use self collisions.  
i@disableexternal   // A value of 0 means this point will use external collisions.  
s@collisionignore   // Stores a pattern for the objects and collision groups to not collide with.  
s@collisiongroup    // Gives the collision group that this point belongs to.  
  
// Internal worker variables (Kept to avoid removing/adding attributes every frame)  
v@pprevious         // For 1st order integration, the previous frames position (beginning of timestep).  
v@plast             // For 2nd order integration, the position from two frames earlier.  
v@vprevious         // For 1st order integration, the previous frames velocity (beginning of timestep).  
v@vlast             // For 2nd order integration, the velocity from two frames earlier.  
p@orientprevious    // For 1st order integration, the previous frames orientation (beginning of timestep).  
p@orientlast        // For 2nd order integration, the orientation from two frames earlier.  
p@wprevious         // For 1st order integration, the previous frames angular velocity (beginning of timestep).  
p@wlast             // For 2nd order integration, the angular velocity from two frames earlier.  
f@dP                // Constraint displacements.  Likely of last iteration.  
f@dPw               // Constraint weights.  Likely of last iteration.  
s@patchname         // Identifies each generated patch in a simulation so it can be updated/replaced.  
// When a point is part of a Pressure constraint, these attrs hold values computed during constraint update.  
v@pressuregradient  // a vector pointing outwards along the direction of greatest volume gain.  
i[]@volumepts       // contains array of the points needed to compute the volume attribute.  
i@volume            // compare against the Pressure constraint’s restlength value.  
```  
## DOP Vellum Constraint Attribute  
There are many types of constraints, so the meaning of these variables is often dependent on the constraint type. They usually live on the primitive.  
```C++  
s@type // Type of the constraint.  
s@type = 'distance' // Each edge in the display geometry is turned into a distance constraint maintaining that edge length.  
s@type = 'stitch' // Stitch points within the same geometry together using distance constraints. The points do not need to actually be connected by geometry. This is useful for keeping jackets closed or preventing pockets from flapping
s@type = 'branchstitch' // 
s@type = 'ptprim' // 
s@type = 'bend' // Each pair of triangles (or implied triangles if input is quads or higher) creates a constraint maintaining the initial dihedral angle between the triangles.
s@type = 'trianglebend' // Each pair of triangles (or implied triangles if input is quads or higher) creates a constraint maintaining the initial dihedral angle between the triangles.
    angle
    tetvolume
    pressure // Each piece, as determined by the Define Pieces parameter, stores its original volume and a many-point constraint is built to maintain it. The enforcement is global, so squishing one place will expand another, like a balloon.
    attach, pin
    attachnormal
    pinorient
    bendtwist
    stretchshear
    tetfiber
    triarap
    tetarap*

f@stiffness // The stiffness of the constraint, which controls how strongly the constraint pulls.
f@restlength
f@restlengthorig
f@dampingratio // Damping reduces jitter by bleeding energy when evaluating the constraint. Too much damping can prevent the constraint from being satisfied. Values less than 1 must be used.
f@stress // Estimate of work done by the constraint (updated by Vellum solver).
s@constraint_tag // The name of the node which created the constraint.
```

## Read Attribute from input
f@myattrib = point(1, `foo`, @ptnum); == f@myattrib = @opinput1_foo;
