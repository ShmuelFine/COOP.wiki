Memory can be managed by the usual heap or by an internal stack-based memory manager.
The usage is the same, but the initialization is different.

For initializing stack-based memory manager, at the beginning of your main(), create an object of memory manager. It will initialize the global memory manager in its constructor and free it when it goes out of scope:
```c
CREATE(MemoryManager, memManager), mem_size_in_bytes, STACK_BASED_MEMORY);
```
Or, for usual heap-based memory:
```c
CREATE(MemoryManager, memManager), mem_size_in_bytes, HEAP_BASED_MEMORY);
```
Then, you can use the NEW macro for allocating memory, both for arrays:
```c
	int * buff = NULL;
	NEW(buff, int[20]);
```
or for classes
```c
	BaseClassExample * m = NULL;
	NEW(m, BaseClassExample);
```
and freeing the memory with DELETE_OBJ, like:
```c
DELETE_OBJ(buff);
```
Don't forget you're in OOP now, [RAII](https://en.cppreference.com/w/cpp/language/raii) !!!