---
Aliases: 
---
> ID: 202204102227
> Tag: [[diagnostic]] [[clang]] 
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

---

# ft_memset

==Draft notes==




### ***What does it does?***

- It copies the behavior of the function `memset`.

```c```

---
### ***To Understand it:***

- It fills c (copy, reproduce) into the string n times
- You can do pointer arithmeritcs, so s+10 would begin the operation at the 10th position

```c```

---
### ***Original function details:*** 

- 
- The _memset_() function shall copy _c_ (converted to an **unsigned char**) into each of the first _n_ bytes of the object pointed to by _s_.[^2] [^3]
- `return`: _s_; no return value is reserved to indicate an error.


###### References:

[^2]: [See manual](https://pubs.opengroup.org/onlinepubs/000095399/)
[^3]: [Example](https://www.geeksforgeeks.org/memset-c-example/?ref=gcse/)

