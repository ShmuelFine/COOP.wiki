## in the *_H_* file:
Syntax:
```cpp
FUN_DECL(Function_name, param1, param2, ...);
```

E.g:
```cpp
FUN_DECL(RectangleArea, int width, int height, int * out_area);
```

## in the *_C_* file:

```cpp
IMPL_FUN(Function_name, param1, param2, ...)
{
   // Your code here
}
END_FUN
```

E.g:
```cpp
FUN_IMPL(RectangleArea, int width, int height, int * out_area)
{
   *out_area = width * height;
}
END_FUN
```

**NOTE!** The return value is used by COOP for exception handling, therefore, you should use pointer IN-OUT parameters for your return values (which is, in fact, a "best practice" in C), like out_area in the example above.

