> ID: 202204121048
> Tag: [[diagnostic]] [[clang]] [[42-libft]]
> Type: #type/napkin 
> Status: #status/sown  
> PRVS: 
> NXT: 
> BRNCH: 

<!-- DRAFT NOTES
 
-->


### ***What does it does?***

- It copies the behavior of the `atoi` standard function.[^1]

---
### ***To Understand it:***

***core***

- Scans a string and returns a integer, if possible.
- Doesn't handle errors.
- Behaves like an equivalence with `strtol` standard function.

***Equivalence with `strtol`***

- Atoi converts a string to an integer, but how?
	- It starts scanning the string.
	- It bypasses white-space [^2].
	- It takes the first non-white-space char and verifies:
		- Is it a sign `-/+` or a digit? 
			- Y: It save the sign and keep going scanning only sequencial digits[^5].
			- N: the sub-string hold nothing[^4], that is, it is empty
	- It builds a sub-string that will be converted to `int`.
	
	- It converts the sub-string using base 10, if the sub-string is non-empty.

---
### ***Original function infos:*** 

- The call atoi(str) shall be equivalent to: `(int) strtol(str, (char **)NULL, 10)` except that the handling of errors may differ. If the value cannot be represented, the behavior is undefined.
- `return`: the converted value if the value can be represented.


#### References:

[^1]: [See manual](https://pubs.opengroup.org/onlinepubs/9699919799/)

[^2]: [See `isspace()` function doc](https://pubs.opengroup.org/onlinepubs/9699919799/functions/isspace.html)
[^4]: "If the subject sequence is empty or does not have the expected form, no conversion is performed" [here](https://pubs.opengroup.org/onlinepubs/9699919799/)
[^5]: "If the value of _base_ is between 2 and 36, the expected form of the subject sequence is a sequence of letters and digits representing an integer with the radix specified by _base_, optionally preceded by a '+' or '-' sign." [here](https://pubs.opengroup.org/onlinepubs/9699919799/)