Exception handling and auto invocation of class d'tors depend on placing the appropriate macros.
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

Notes: it's possible to have "unmanaged" scopes - that do not start/end with SCOPE_START...END_SCOPE. However, it's on your conscience. 