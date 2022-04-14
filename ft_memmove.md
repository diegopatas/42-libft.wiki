> ID: 202204131325
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> Context: 
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of the `memmove` standard function.[^1]

---
### ***Explanation:***

- It copies the bytes from an object to another
- The result is like the objects doesn't overlap, like if it have used a temporary array as an auxiliar
- In order to mime this behavior, we use the strategy pointed in this reference[^2] and in this reference [^3]

```c```

---
### ***Infos from the Official Doc:*** 

- The _memmove_() function shall copy _n_ bytes from the object pointed to by _s2_ into the object pointed to by _s1_. Copying takes place as if the _n_ bytes from the object pointed to by _s2_ are first copied into a temporary array of _n_ bytes that does not overlap the objects pointed to by _s1_ and _s2_, and then the _n_ bytes from the temporary array are copied into the object pointed to by _s1_.
- `return`: s1


#### References:

[^1]: [See manual](https://pubs.opengroup.org/onlinepubs/9699919799/)

[^2]: [Geeks for Geeks](https://www.geeksforgeeks.org/write-memcpy/?ref=gcse)
[^3]: [Write your own memmove](https://aticleworld.com/memmove-function-implementation-in-c/)