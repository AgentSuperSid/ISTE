https://leetcode.com/problems/linked-list-cycle/

Given head, the head of a linked list, determine if the linked list has a cycle in it.
There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to. Note that pos is not passed as a parameter.
Return true if there is a cycle in the linked list. Otherwise, return false.

### Solution
- I was thinking something like checking if the position of next node is smaller than the current node by doing like traverse/head to get position. 
- This means it went back.
- It wont work cuz division operation on pointers is not possible. Also since their not together in memory so the addresses will be random for each node.
- So even subtraction method wont work. 
- Then I checked the topics section and it included `Hashmaps`. So then I realised that I could use **unordered_map** to check for repetion of nodes based on address.
- Then I learnt about **unordered_set**. Using this would be more efficient here because we just had to check if an address exists.

```C++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    bool hasCycle(ListNode *head) 
    {

        if(head==nullptr || head->next==nullptr)
        {
            return false;
        }
        ListNode *traverse;
        traverse=head;
        unordered_set<ListNode*> set;
        while(traverse!=nullptr)
        {
            if(set.contains(traverse))
                {
                    return true;
                }
        
            set.insert(traverse);
            traverse=traverse->next;
        }
        return false;
    }
};
```
#### Time Complexity
`O(n)`
#### Space Complexity
`O(n)`
### Explanation
- Eg: head =[3,2,0,-4], pos =1
- `traverse` is used to traverse the linked list.
- `traverse` points to **head** intially, that is at `3`.
- A while loop is used to traverse each node.
- The below code is used to check if the address of the current node is present in the set `set`.
```
 while(traverse!=nullptr)
        {
            if(set.contains(traverse))
                {
                    return true;
                }
        
            set.insert(traverse);
            traverse=traverse->next;
        }
```
- If it is present then it returns `true`, else the address getss appended to `set` and `traverse` points to the next node.
- Here `3` doesnt exist, so it gets inserted and `traverse` points to `2`.
- This keeps on happening for `2,0,-4`.
- Then when `traverse` points to the next node, that is `2` again(Since pos=1), its address already exists in `set`.
- So the code will return `true`.


### What I Learned

- What is `unordered_set` and its usage and operations with node pointers.
- I tried using it like `unordered_map` (mp[ptr]++ etc) but I then realised that it had its own built in functions. Some of them are,
```
Insertion / removal
seen.insert(x)        // add x
seen.erase(x)          // remove x by value (returns count removed: 0 or 1)
seen.clear()            // remove everything

Lookup
seen.count(x)           // 1 if present, 0 if not
seen.find(x)            // iterator to x, or seen.end() if not found
seen.contains(x)        // C++20 only — true/false directly

Size / state
seen.size()              // number of elements
seen.empty()             // true if no elements 
```
