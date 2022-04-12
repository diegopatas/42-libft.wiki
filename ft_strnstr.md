> ID: 202204111134
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of the `strnstr` standard function.[^1]

---
### ***To Understand it:***

- Scan the target string until the nth position
- If you suspect that you found, scan target string and compare with the base string
- If they match, return `ptr` to the first address where you start the scanning of the comparasion, or null with you don't find anything
- If you don't have a base string, return the target string

- In the snippet bellow the `ptr` return `null`
- Only the first 4 char are searched

```c
const char *largestring = "Foo Bar Baz";
const char *smallstring = "Bar";
char *ptr;
 
ptr = strnstr(largestring, smallstring, 4);
```

---
### ***Original function infos:*** 

- The strnstr() function locates the first occurrence of the null-terminated string s2 in the string s1, where not more than n characters are searched. Characters that appear after a `'\0'`character are not searched.
- `return`: 
	- if `str2` == null, return `str1`;
	- if `str2` not found, return `NULL`;
	- if `str2` is found, return `&str1[char founded]`


#### References:

[^1]: [See manual](https://www.codecogs.com/library/computing/c/string.h/strstr.php?alias=strnstr)

