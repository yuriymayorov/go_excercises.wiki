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

## Implement a function void `reverse(char* str)` on C or C+. Function must do a cyclic shift of the string which ends with null symbol
### Solution
Let's find end of string (pre-end of string, because last symbol is `null`).
Then we must swap chars from start to end while pointer don't third in the center.
[CGO](https://golang.org/cmd/cgo/) is used in this solution:



Code
``` C++
//strutil.h
void reverse(char* str){
    char* end = str;
    char tmp;
    if (str) {
    	while (*end) {
    		++end;
    	}
    	--end;
    	while (str < end){
    		tmp = *str;
    		*str++ = *end;
    		*end-- = tmp;
    	}
    }
}
```
``` go
// #include "strutil.h"
import "C"

func Reverse(str string) string {
	ch := C.CString(str)
	C.reverse(ch);
	res := C.GoString(ch);
	return res
}
```
Estimate time: O(n) Estimate required memory: O(1)