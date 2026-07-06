https://leetcode.com/problems/linked-list-cycle/
Given head, the head of a linked list, determine if the linked list has a cycle in it.
There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to. Note that pos is not passed as a parameter.
Return true if there is a cycle in the linked list. Otherwise, return false.

### Solution
- I was thinking something like checking if the size of position of next node is smaller than the current node by doing like traverse/head to get position. 
- This means it went back.
- It wont work cuz division operation on pointers is not possible. Also since their not together in memory so the addresses will be random for each node.
- So even subtraction method wont work. 
- Then I checked the topics section and it included `Hashmaps`. So then I realised that I could use **unordered_map** to check for repetion of nodes based on address.
- Then I learnt about **unordered_set**. Using this would be more efficient here because we just had to check if an address exists.

```C++

```
#### Time Complexity
`O()`
#### Space Complexity
`O()`
### Explanation (with testcase tracing)
- 
```

```
- At this point, the value of `the variable to be returned` is ` `.


### What I Learned
- What is `unordered_set` and its usage and operations with node pointers.
- I tries using it like `unordered_map` (mp[ptr]++ etc) but I then realised that it had its own built in functions. Some of them are:
  - 
