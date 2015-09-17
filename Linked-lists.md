## Implement algorithm which deletes all duplicates from linked list
### Solution
To delete all copies from linked list we need before to find them. Map is suitable for this purpose.
The algorithm performs a pass list and adds elements to map. When copy is found algorithm removes an element from linked list:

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

## Write a function that returns k elenent of linked list from the end
### Solution
Iterative solution. We can use 2 pointers p1 and p2. At first both are points to the begin of list. We can move forward p2 on k nodes. Then we starts move both pointers simultaneously. When p2 will reach the end,
p1 points to needed element.
Code:
``` go
func NthToLast(head *LinkedListNode, k int) *LinkedListNode {
	if k <= 0 { 
		return nil 
	}

	p1, p2 := head, head

	for i:=0; i < k - 1; i++ {
		if p2 == nil {
			return nil
		}
		p2 = p2.next
	}
	if p2 == nil {
		return nil
	}

	for p2.next != nil {
		p1 = p1.next
		p2 = p2.next
	}

	return p1
}
```
Estimate time: O(n) Estimate required memory: O(1)

## Write a function that removes node from linked list 
### Solution
We solve the task if we copy data from next node to current and then delete next node .
Code:
``` go
func DeleteNode(node *LinkedListNode) bool{
	if node == nil || node.next == nil {
		return false
	}

	next := node.next
	node.data = next.data
	node.next = next.next
	node = next

	return true
}
```
Estimate time: O(1) Estimate required memory: O(1)