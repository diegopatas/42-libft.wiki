> ID: 202204111019
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of `strncmp` std function.

---
### ***To Understand it:***

- It compares the chars;
- To compare it calculates de difference
- It returns the int related to that difference

```c```

---
### ***Original function infos:*** 

- The _strncmp_() function shall compare not more than _n_ bytes (bytes that follow a null byte are not compared) from the array pointed to by _s1_ to the array pointed to by _s2_.[^1]
- `return`: 


#### References:

[^1]: [See manual](https://pubs.opengroup.org/onlinepubs/000095399/)

