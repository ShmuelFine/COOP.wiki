# Classes

All files mentioned here can be found in the COOP_C_TestProxy project

## In the H file:
```c
#ifndef __MY__RECTANGLE__H__
#define __MY__RECTANGLE__H__
```
First include coop.h:
```c
#include "coop.h"
```
Then, we define the class name and member fields:
In this example we define a class named "Rectangle":
```c
	DEF_CLASS(Rectangle);
	// Define member fields here. e.g:
	int hight;
	int width;
	END_DEF(Rectangle);
```
In the following section, we define our member functions.
First of all, in the first line, we define c'tor params, 
and then, each function is defined with FUNCTION_PTR macro:
```c
	FUNCTIONS(Rectangle, /*ctor params:*/ int hight, int width);
	FUNCTION_PTR(Rectangle, /*func. name:*/ GetSideLength, /*func. params:*/int side_idx, int * ret_val);
	FUNCTION_PTR(Rectangle, /*func. name:*/ GetArea, /*func. params:*/ int * ret_val);
	END_FUNCTIONS(Rectangle);
```
And that's it for the H !!

## In the C file:
```c
#include "Rectangle.h"
```
First, take care of c'tor and d'tor:

```c
DEF_CTOR(Rectangle, int hight, int width)
{
	_this->hight = hight;
	_this->width = width;
}
END_CTOR
```
NOTE: Your this pointer is called **_this** !

```c
DEF_DTOR(Rectangle)
{
   //Nothing to do here...
}
END_DTOR
```
And let's now move on to function implementation:
```c
FUNCTION_IMPL(Rectangle, GetArea, int* ret_val)
{
	*ret_val= _this->hight * _this->width;
}
END_FUNCTION_IMPL;

FUNCTION_IMPL(Rectangle, GetSideLength, int side_idx, int * ret_val)
{
	*ret_val= side_idx == 0 ? _this->hight : _this->width;
}
END_FUNCTION_IMPL;
```

And finally, you **MUST** repeat once again the functions list, this time for binding them to the vTable of the class:
```c
INIT_CLASS(Rectangle)
BIND(Rectangle, GetArea);
BIND(Rectangle, GetSideLength);
END_INIT_CLASS
```

And your class is ready to use!
Dtors will be called auto-magically if you'll follow the instructions in this wiki :)

## Using instructions:
in some other C file:
for creating an object:
```c
CREATE_OBJECT(/*class name:*/Rectangle, /*instance name:*/Rect), /*ctor params:*/ 10, 3);
```
And for calling a function, use the FUN and CALL macros:
```c
FUN(pointer_to_instance, func_name), func_params,comman,delimited,list CALL;
```
e.g  (taken from ClassUnitTest.c file in the COOP_C_TestProxy project):
```c
IMPL_FUN(Rectangle_SanityTest)
{
	// Arrange
	CREATE_OBJECT(Rectangle, Rect), 10, 3);

	// Act
	int retVal = 0;
	FUN(/*pointer to instance:*/&Rect, /*func. name:*/GetArea), /*func. params:*/ &retVal CALL;
	
	// Assert
	ASSERT(retVal == 10 * 3);

}END_FUN
```

Have fun!