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

Code:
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

## Write a function which detect if two string are permutation of each other
### Solution
Permutations have a feature, that each letter of one string contains the same number of times in other string.
We just need to count how many times we found character in the string. And than compare arrays for each string.
Important, that we use ASCII character set.

Code:
``` go
func IsPermutation(s1 string, s2 string) bool {
	if len(s1) != len(s2) {
		return false
	}

	var letters [256]int
	for _, c := range s1 {
		letters[c]++;
	}

	for i := 0; i < len(s2); i++ {
		letters[s2[i]]--
		if letters[s2[i]] < 0 {
			return false
		}
	}

	return true
}
```
Estimate time: O(n) Estimate required memory: O(1)

## Write a function that compress string based on count of repeating letters. Example: aabcccccaaa->a2b1c5a3.
Method should return source string. If compressed string is larger than source.
### Solution
We should use string buffer for this task. Let's count successively repeating letters and write them to our buffer:

Code:
``` go
func Compress(str string) string {
	size := countCompression(str)
	if (size >= len(str)) {
		return str
	}

	var buffer bytes.Buffer

	last := str[0]
	count := 1
	for i := 1; i < len(str); i++ {
		if str[i] == last{
			count++
		} else {
			buffer.WriteString(string(last))
			buffer.WriteString(strconv.Itoa(count))
			last = str[i]
			count = 1
		}
	}	

	buffer.WriteString(string(last))
	buffer.WriteString(strconv.Itoa(count))
	return buffer.String()
}
```
Estimate time: O(n) Estimate required memory: 0(n)