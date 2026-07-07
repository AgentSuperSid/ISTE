https://leetcode.com/problems/remove-nth-node-from-end-of-list/

Given the `head` of a linked list, remove the `nth` node from the end of the list and return its head.

### Solution
- The idea I had was first to get the number of nodes in the linked list and store it in `size`.
- Then after traversing again till `size-n`, we point the node before the node to be removed to the next node.
```C++
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) 
    {
        if(head==nullptr)
        {
            return head;
        }

        int size=0;
        ListNode *tmp;
        tmp=head;
        while(tmp!=nullptr)
        {
            ++size;
            tmp=tmp->next;
        }
        if(size==n)
        {
            return head->next;
        }
        tmp=head;
        int end=size-n;
        for(int i=0;i<end-1;i++)//The next node after this is the node to be removed
        {
            tmp=tmp->next;
        }
        tmp->next=tmp->next->next; 

        return head;

    }
};
```
- In many cases like if the linked list had only 1 or 2 nodes or if the n value is equal to the number of nodes I would get errors for `end=size-n`.
- This is because in those cases the value of `end` would be negative and we can't have a negative position.
- So I came up with this `if` statement
  ```
  if(size==n)
        {
            return head->next;
        }
  ```
  
#### Time Complexity
`O(n)`(Where **n** is number of nodes in the linked list.
#### Space Complexity
`O(1)`

### Explanation
- Eg: head = [1,2,3,4,5], n = 2
- So here we are supposed to remove `4`.
- First thing we need is the total number of nodes in the linked list and store it in `size`. For that we will need a loop.
- I used `tmp` for traversal.
```
 while(tmp!=nullptr)
        {
            ++size;
            tmp=tmp->next;
        }
```
- Once you get the size then we need to again traverse and reach the node to be removed.
- For this we use another loop which ends at `size-n`(pos=5-2=3), which is where the our node(`4`) resides.
- We will stop at `3`  for making the pointer changes in the nodes.
```
tmp=head; // To reset the value of tmp
        int end=size-n;
        for(int i=0;i<end-1;i++)//The next node after this is the node to be removed
        {
            tmp=tmp->next;
        }
```
- Now make `3` point to `5` and then return `head`.
```
 tmp->next=tmp->next->next; 

        return head;
```
- This will give our output for `head`=[1,2,3,5].
