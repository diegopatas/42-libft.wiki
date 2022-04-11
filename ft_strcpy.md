# ft_strcpy

***What does it does?***

- It copies the behavior of `strcpy` std function.

---
***Original function:  notes*** 

- The _strcpy_() function shall copy the string pointed to by _s2_ (including the terminating null byte) into the array pointed to by _s1_. If copying takes place between objects that overlap, the behavior is undefined.
- `return`: _s1_; no return value is reserved to indicate an error.


***Explanation***

- Copy a string to another
- Truncate the string-destination with '\\0'
- Don't handle with overflows
- Return string of destination

---
***Useful information***



***References: [Check the online manual here.](https://pubs.opengroup.org/onlinepubs/000095399/)***

***Draft***


