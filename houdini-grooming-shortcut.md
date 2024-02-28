```
def brushShortcut(kwargs, brushIndex=6, constLen=False, lockRoot=True, scatter=False, drawOnSkin=False):
    '''
    0       Draw brush
    1       Plant
    2       Delete
    3       Cull
    4       Cut
    5       Brush
    6       Sculpt
    7       Sculpt with Physics
    8       Straighten
    9       Lift
    10      Adjust Length
    11      Smooth
    12      Orient
    13      Paint template
    14      Move
    15      Relax
    16      Clump
    17      Blur
    18      Deintersect
    19      Paint mask
    20      Paint group
    21      Transform handle
    22      Resample utility
    23      Twist utility
    24      Mirror utility
    '''
    node = hou.selectedNodes()[0]
    kwargs['node'] = node
    kwargs['node'].parm('tool').set(brushIndex)
    if brushIndex==0:
        kwargs['node'].parm('drawcurvetype').set(0)
        kwargs['node'].parm('drawonskin').set(drawOnSkin)
        kwargs['node'].parm('drawsegmode').set(1)
        kwargs['node'].parm('drawseglength').set(0.1)        

    if brushIndex==6:
        kwargs['node'].parm('sculptlockroot').set(lockRoot)
        kwargs['node'].parm('sculptdoconstrain').set(constLen)        
    if brushIndex==1:
        kwargs['node'].parm('plantmode').set(scatter)
brushShortcut(kwargs, brushIndex=6, constLen=False, lockRoot=False, scatter=False, drawOnSkin=False)
```