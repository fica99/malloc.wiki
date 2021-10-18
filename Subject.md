# Subject Description

## General Instructions

* This project will be corrected by humans only. You’re allowed to organise and name your files as you see fit, but you must follow the following rules.
* The library must be named **libft_malloc_$HOSTTYPE.so**.
* A **Makefile** or something similar must compile the project and must contain the usual rules. It must recompile and relink the program only if necessary.
* Your Makefile will have to check the existence of the environment variable _$HOSTTYPE_. If it is empty or non-existant, to assign the following value: `[uname -m]_[uname -s]`
```
ifeq ($(HOSTTYPE),)
    HOSTTYPE := $(shell uname -m)_$(shell uname -s)
endif
```
* Your Makefile will have to create a symbolic link **libft_malloc.so** pointing to **libft_malloc_$HOSTTYPE.so** so for example:
```
libft_malloc.so->libft_malloc_intel-mac.so
```
* If you are clever, you will use your library for your **malloc**. Submit also your folder **libft** including its own **Makefile** at the root of your 
repository. Your **Makefile** will have to compile the library, and then compile your project.
* You are allowed a global variable to manage your allocations and one for the thread-safe.
* Your project must be clean code even without norm if it’s ugly you will get 0.
* You have to handle errors carefully. In no way can your function leads to undefined behaviour or segv.
* Within the mandatory part, you are allowed to use the following functions:
    * _mmap_(2)
    * _munmap_(2)
    * _getpagesize_(2 or 3 depending on OS)
    * _getrlimit_(2)
    * The authorized functions within your libft(write(2) par exemple;-))
    * The functions from libpthread
* You are allowed to use other functions to complete the bonus part as long as their use is justified during your defence. Be smart!

## Mandatory part

This mini project is about writing a dynamic allocation memory management library. So that you can use it with some programs already in use without modifying them or recompiling, you must rewrite the following libc functions malloc(3), free(3) and realloc(3).

Your functions will be prototyped like the sytems ones:
```
#include <stdlib.h>
void free(void *ptr);
void *malloc(size_t size);
void *realloc(void *ptr, size_t size);
```

* The malloc() function allocates "size" bytes of memory and returns a pointer to the allocated memory.
*  The realloc() function tries to change the size of the allocation pointed to by "ptr" to "size", and returns "ptr". If there is not enough room to enlarge the memory allocation pointed to by ptr, realloc() creates a new allocation, copies as much of the old data pointed to by "ptr" as will fit to the new allocation, frees the old allocation, and returns a pointer to the allocated memory