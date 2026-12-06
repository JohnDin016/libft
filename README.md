*This project has been created as part of the 42 curriculum by jadous.*

## Description

**Libft** is a custom C library built from scratch for the 42 curriculum. Its goal is to recreate standard C functions, plus extra helpers for string, memory, and linked lists, and compile them into a reusable library (`libft.a`) for the future projects.

## Instructions 

### Compilation
Run these commands in the root folder:

* `make` - compiles the library into `libft.a`
* `make clean` - removes object files (`.o`)
* `make fclean` - removes object files and `libft.a`
* `make re` - rebuilds the library from scratch

### Usage
Include the header in your C file:
```c
#include "libft.h"
```

Compile your program with `libft.a`:
```bash
cc main.c libft.a
```
## Library Overview

* **Libc functions:** Character checks (`is*`, `to*`), string and memory handling (`str*`, `mem*`, `bzero`), plus `ft_atoi`, `ft_calloc`, and `ft_strdup`.
* **Additional functions:** String utilities (`ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri`) and file descriptor output (`ft_put*_fd`).
* **Linked lists:** Creating, modifying, iterating, and freeing singly linked lists (`ft_lst*`).

## Resources

* Linux `man` pages (`man 3`) and standard C documentation.
* **AI Usage:** Used to understand C concepts (pointers, memory, edge cases), review code logic for evaluation, and help write this README.