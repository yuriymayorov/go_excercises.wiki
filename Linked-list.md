## Implement algorithm which deletes all duplicates from linked list
### Solution
To delete all copies from linked list we need before to find them. Map is suitable for this purpose.
The algorithm performs a pass list and adds elements to map. When copy is founded algorithm deletes an element from linked list:

Code:
``` go
func DeleteDuplicates(node *LinkedListNode) {
	m := make(map[int]bool)
	var prev *LinkedListNode
	for node != nil {
		if _, ok := m[node.data]; ok {
  			prev.next = node.next
		} else {
			m[node.data] = true
			prev = node
		}
		node = node.next
	}
}
```
Estimate time: O(n) Estimate required memory: O(n)