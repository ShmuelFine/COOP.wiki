When using an inner scope, e.g. inside an if-else statement or as a loop body, one should use the
```cpp
{ SCOPE_START;
    // ... 
SCOPE_END; }
```
macros. 

The reason is simple: Those macros take care of 
1. Exception handling.
2. Calling destructors of objects defined inside the scope.

So, how does it look like?
```cpp
IMPL_FUN(RectangleArea, int width, int height, int * out_area)
{
   if (width < 0 || height < 0)
   {
      SCOPE_START;
      *out_area = -1;
      SCOPE_END;
   }
   else
     *out_area = width * height;
}
END_FUN
```

NOTE: In the else block, we don't have the SCOPE_START/END macros, which is OK but bear in mind that this scope is now "unmanaged".
