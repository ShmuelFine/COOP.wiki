Exception handling and auto invocation of class d'tors depends on placing the appropriate macros.
You've already familiar with FUN_IMPL...END_FUN macros, but what happens if we have an inner scop, like a loop?
In such case, you must indicate scope limits using **SCOPE_START** ... **END_SCOPE **like this:

```cpp
FUN_IMPL(LOCAL_SCOPE__LoopScopeSanityTest)
{
	for (int i = 0; i < 100; i++)
	{
		SCOPE_START;
		CREATE(Rectangle, rect), i * 20, 50 + i);
		// Do something ...
		END_SCOPE; /*the rect dtor is called here!*/
	}
}
END_FUN
```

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
