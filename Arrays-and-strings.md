## Implement algorithm which deterimine if all characters occur once in string
### Solution
Suppose that string contains only [ASCII](http://www.asciitable.com/) characters.
Function returns `false` if length of string is more than characters count in alphabet (256).
Let's create an array with boolean values. Each i-index value indicates if string contains i symbol from alpabet.
Function return false If we find this symbol second time.

Code:
``` go
func IsUniqueChars(str string) bool {
	if len(str) > 256 {
		return false
	}

	var charSet [256]bool
	for i := 0; i < len(str); i++ {
		val := int(str[i])
		if charSet[val] {
			return false
		}
		charSet[val] = true
	}

	return true
}
```
Estimate time: O(n) Estimate required memory: O(1)