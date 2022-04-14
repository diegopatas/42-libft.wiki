> ID: 202204121558
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of the `memchr` standard function.[^1]

---
### ***To Understand it:***

- It scan the string byte by byte n times.
- If it founds the char `c`, then it returns a pointer pointing to that byte.
- Otherwise it returns a null pointer.

---
### ***Original function infos:*** 

- The _memchr_() function shall locate the first occurrence of _c_ (converted to an **unsigned char**) in the initial _n_ bytes (each interpreted as **unsigned char**) pointed to by _s_.
- `return`: a pointer to the located byte, or a null pointer if the byte is not found.


#### References:

[^1]: [See manual](https://pubs.opengroup.org/onlinepubs/9699919799/)

