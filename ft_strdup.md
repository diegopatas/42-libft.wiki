> ID: 202204132239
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

- It copies the behavior of the `strdup` standard function.[^1]

---
### ***Explanation:***

- It calculates the length of the string source;
- It allocates heap memory to the string copied;
- It copies the values;
- It return the pointer to the memory allocated.

---
### ***Infos from the Official Doc:*** 

-The _strdup_() function shall return a pointer to a new string, which is a duplicate of the string pointed to by _s_. The returned pointer can be passed to _free_() A null pointer is returned if the new string cannot be created. 
- `return`: a pointer to a new string on success. Otherwise, it shall return a null pointer.


#### References:

[^1]: [See manual](https://pubs.opengroup.org/onlinepubs/9699919799/)

