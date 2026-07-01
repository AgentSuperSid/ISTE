https://leetcode.com/problems/merge-two-sorted-lists/

You are given the heads of two sorted linked lists `list1` and `list2`.
Merge the two lists into one **sorted** list. The list should be made by splicing together the nodes of the first two lists.
Return the head of the merged linked list.

### Solution
- I was still learning the fundamentals of linked list so it took a lot of time for each step.
```C++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) 
    {
        if(list1==nullptr)
            return list2;
        else if(list2==nullptr)
            return list1;
        
        else
        {
            ListNode *curr1,*prev1,*temp1; 
            ListNode *curr2,*temp2;
            curr1=list1; 
            curr2=list2;
            temp1=list1->next;
            temp2=list2->next;
           
            if(list1->val>=list2->val)
            {   
                curr2->next=curr1;
                list1=curr2;
                prev1=curr2; 
                curr2=temp2;
                if(temp2!=nullptr)
                {
                    temp2=temp2->next;
                }
            }
            
            while(curr1!=nullptr && curr2!=nullptr)
            {
                if(curr2->val<=curr1->val)
                {
                    prev1->next=curr2;
                    curr2->next=curr1;
                    prev1=curr2;
                    curr2=temp2;
                    if(temp2!=nullptr)
                    {
                        temp2=temp2->next;
                    }
                   
                }
                else
                {
                    prev1=curr1;
                    curr1=temp1;
                    if(temp1!=nullptr)
                    {
                        temp1=temp1->next;
                    }
                }
                    
            }

            if(curr1==nullptr)
            {
                prev1->next=curr2;
            }
            return list1;

        }
    }
};
```
#### Time Complexity
`O(m + n)` (where `m` and `n` are sizes of `list1` and `list2` respectively).
#### Space Complexity
`O(1)`
### Explanation
- The first `if-else` statements were the gaurd clasuses to return directly in case there are empty lists
```
if(list1==nullptr)
            return list2;
        else if(list2==nullptr)
            return list1;
```
- Then the `else` block after initializing the pointers to traverse the lists, the next `if` block is to add the first node of `list2` to `list1` in case its smaller.
- The `if-else` case in the `while` loop coming later doesnt cover this case.
```

            if(list1->val>=list2->val)
            {   
                curr2->next=curr1;
                list1=curr2; // Since the head of list1 has changed
                prev1=curr2; 
                curr2=temp2;
                if(temp2!=nullptr) //Once it points to null, then last iteration it will try to point
                {                  // to nullptr->next which is not possible. So if block.
                    temp2=temp2->next;
                }
            }
```
- Then, the while loop iterates till either `curr1` or `curr2` traverses outside their list.
- During that if the node in `list2` is smaller than the node in `list1` during traveral, the node from `list2` will get added to `list1` at that position.
```
while(curr1!=nullptr && curr2!=nullptr)
            {
                if(curr2->val<=curr1->val)
                {
                    prev1->next=curr2;
                    curr2->next=curr1;
                    prev1=curr2;
                    curr2=temp2;
                    if(temp2!=nullptr)
                    {
                        temp2=temp2->next;
                    }
                   
                }
                else
                {
                    prev1=curr1;
                    curr1=temp1;
                    if(temp1!=nullptr) 
                    {
                        temp1=temp1->next;
                    }
                }
                    
            }
```
- Next line you just connect the last node of `list1` to first of the remaining node of `list2` if `list1` is shorter.
- Else anyways the remaining nodes are already in `list1` so no need to worry.
```
 if(curr1==nullptr)
            {
                prev1->next=curr2;
            }
            return list1;
```
- I understood a lot about the working of linked lists when applied in code.

### What I Learned
- ListNode* a,b,c only makes `a` a pointer not all three.
- `temp1=list1->next;` doesnt do linking. `list1->next=temp1` links the node of list1 to node pointed by temp1.
