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
```