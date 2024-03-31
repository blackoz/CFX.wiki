```
int match = -1;

if(hasprimattrib(0, "objname") && hasprimattrib(1, "objname")) 
{
    match = findattribval(1, "primitive", "objname", s@objname);
    
    if(match == -1)
    {
        removeprim(0, i@primnum, 1);
    }
}

if(hasprimattrib(0, "groupName") && hasprimattrib(1, "groupName")) 
{
    match = findattribval(1, "primitive", "groupName", s@groupName);
    
    if(match == -1 && find(uniquevals(1, "prim", "groupName"), "") == -1) 
    {
        removeprim(0, i@primnum, 1);
    }
}

if(hasprimattrib(0, "shapeName") && hasprimattrib(1, "shapeName")) 
{
    match = findattribval(1, "primitive", "shapeName", s@shapeName);
    
    if(match == -1 && find(uniquevals(1, "prim", "shapeName"), "") == -1) 
    {
        removeprim(0, i@primnum, 1);
    }
}
```

