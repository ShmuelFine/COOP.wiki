(The following examples are taken from COOP_C_TextProxy project)
Suppose we have a base class: 
Two fields, one function:
```c
	DEF_CLASS(BaseClassExample);
	int hight;
	int width;
	END_DEF(BaseClassExample);

	FUNCTIONS(BaseClassExample, int hight, int width);
	MEM_FUN_DECL(BaseClassExample, GetVolume, int* retVal);
	END_FUNCTIONS(BaseClassExample);
```

Let's inherit from it:
## In the H file (DerivedClassExample.h)
Define the class using DEF_DERIVED_CLASS ... END_DEF_DERIVED:
```c
#include "BaseClassExample.h"

	DEF_DERIVED_CLASS(DerivedClassExample, BaseClassExample);
	int depth;
	END_DEF_DERIVED(DerivedClassExample);
```

And overloaded member functions with DERIVED_FUNCTIONS ... END_DERIVED_FUNCTIONS:

```c
	DERIVED_FUNCTIONS(DerivedClassExample, BaseClassExample, int hight, int width, int depth)
	FUN_OVERRIDE(BaseClassExample, GetVolume, int* retVal);
	END_DERIVED_FUNCTIONS(DerivedClassExample);
```
Note: FUN_OVERRIDE accepts the base class where the function is first defined as the first argument, not the current inheriting class.

For "new" functions that do not override anything - use MEM_FUN_DECL as usual:
```c
	DERIVED_FUNCTIONS(DerivedClassExample, BaseClassExample, int hight, int width, int depth)
	FUN_OVERRIDE(BaseClassExample, GetVolume, int* retVal);
	MEM_FUN_DECL(DerivedClassExample, JustReturn10, int* retVal);
	END_DERIVED_FUNCTIONS(DerivedClassExample);
```

That's all for the H!

## In the C file (DerivedClassExample.c)

In the c'tor:
```c
DEF_DERIVED_CTOR(DerivedClassExample, BaseClassExample, int hight, int width, int depth) SUPER, hight, width ME
{
	_this->depth = depth;
}
END_DERIVED_CTOR
```

We explicitly call the base class c'tor using the SUPER, ... ME macro in the end (which encloses the base class c'tor params). If the base class would have had empty c'tor this line would have been:
```c
DEF_DERIVED_CTOR(DerivedClassExample, BaseClassExample, int hight, int width, int depth) SUPER ME
```
Without any params in between.

D'tor as no params, so calling base d'tor as well doesn't require much:
```c
DEF_DERIVED_DTOR(DerivedClassExample, BaseClassExample)
{ 
}
END_DERIVED_DTOR
```

Now let's override GetVolume: base class had width and height, this one has depth as well.
```c
FUN_OVERRIDE_IMPL(DerivedClassExample, BaseClassExample, GetVolume, int* retVal)
{
	int retVal = 0;
	
	FUN_BASE(_this, GetVolume), & retVal CALL;

	retVal *= _this->depth;

}
END_FUN
```
**Note** the invocation of the base class function by the FUN_BASE macro 👍!

Let's implement our non-virtual non-overriding function with the usual class macros:
```c
MEM_FUN_IMPL(DerivedClassExample, JustReturn10, int* retVal)
{
	*retVal = 10;
}
END_FUN
```

And of course, here as well, you **MUST** define the function bindings:
```c
INIT_DERIVED_CLASS(DerivedClassExample, BaseClassExample);
BIND_OVERIDE(DerivedClassExample, BaseClassExample, GetVolume);
BIND(DerivedClassExample, JustReturn10);
END_INIT_CLASS
```
Note that GetVolume is virtual overrided hence BIND_OVERIDE is used while JustReturn10 is simple non virtual hence the usual BIND is used.

For full code please refer to COOP_C_TextProxy project.

Hurray!


