# linked list

A linked list is a way to store a sequence of items where each item holds a pointer to the next one.unlike an array, the items do not need to sit next to each other in memory - each node can be anywhere  and you find the next one by following its pointer. Think of it like a scavenger hunt: each clue tells you where the next one is hidden.

This implementation is a **singly linked list** - pointers only go in one direction(forward). it also tracks both ends of the list(head and tail), so you can add to either end instantly without walking through all the nodes first.

## How it works

Each `Node` holds a value and a `Next` pointer. The list tracks `head`(front) and `tail`(back) so it can add to either end without traversal.

```
head                tail
 |                    |
[A] -> [B] -> [C] -> [D] -> None
```
Removing form the **tail** is O(n) because there is no `prev` pointer - the list must walk forward to find the second-to-last node.

## Operations

| method | description | time|
| `add_to_head(node)`| prepend a node| O(1)|
| `add_to_tail(node)`|append to a node| O(1)|
|`remove_from_head(node)`| remove and return the head node | O(1)|
|`remove_from_tail(node)`| remove and return the tail node| O(n)|

## Files

| file | content   |
|`node.py`| `node` class - value and next pointer|
|`linked_lists.py` | `linkedList` class|
|`test_linked_lists_remove.py`| edge case for removal|
| `test_node.py`| node unit tests  
