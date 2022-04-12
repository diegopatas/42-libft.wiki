> ID: 202204111459
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of the `strlcat` standard function.[^1]

---
### ***To Understand it:***

- It appends not more than N `char` from the string `src` to the string `dest`
- Or it appends the whole `src` including the `\'0'` if the string is less than N.
- It not verifies if the string `dest` is large enough.

---
### ***Original function infos:*** 

- The **strlcat** function appends not more than N count characters from `src` append, and then adds a terminating `'\0'`.
- `return`: the pointer to `dest`.


#### References:

[^1]: [See manual](https://www.codecogs.com/library/computing/c/string.h/strcat.php)
