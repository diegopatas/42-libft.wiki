# ft_memcpy

***What does it does?***

- It copies the behavior of `memcpy` std function

---
***Original function:  notes*** 

> The _memcpy_() function shall copy _n_ bytes from the object pointed to by _s2_ into the object pointed to by _s1_. If copying takes place between objects that overlap, the behavior is undefined.
- `return`: > _s1_; no return value is reserved to indicate an error.


***Explanation***

- It copies the content of the src to the dest
- It doesn't check for the overflow of the dest
- It includes '\\0' at the end (check the original behavior)

---
***Useful information***


***References: [Check the online manual here.](https://pubs.opengroup.org/onlinepubs/000095399/)***

***Draft***


