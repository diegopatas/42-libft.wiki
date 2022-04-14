# ft_strchr

***What does it does?***

- It copies the behavior of the `strchr` std function.

---
***Original function:  notes*** 

- The _strchr_() function shall locate the first occurrence of _c_ (converted to a **char**) in the string pointed to by _s_. The terminating null byte is considered to be part of the string.
- `return`: a pointer to the byte, or a null pointer if the byte was not found.

***Explanation***

- Convert the c to a char;
- Try to find the first time where the char appears into the string
- Return the pointer to the position or return null

---
***Useful information***

- `const` qualifiers guarantees that the original location of the pointer doesn't change
- So, we don't need to save the first position of the pointer passed as a parameter

***References: [Check the online manual here.](https://pubs.opengroup.org/onlinepubs/000095399/)***

***Draft***


