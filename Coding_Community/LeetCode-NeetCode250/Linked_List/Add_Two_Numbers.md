### [*Add Two Numbers*](https://leetcode.com/problems/add-two-numbers/)

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.
You may assume the two numbers do not contain any leading zero, except the number 0 itself.

### Solution
- Till now whichever questions I solved, I never created a new linked list and created a node, it was usually altering existing lists.
- So I had a bit confusion of how to add those values to a linked list. Later I learnt that I need to do `new ListNode(value)`.
- I had previously learnt that after finding sum for each digit, divide it by 10 to get the carry which can be added to the next digit and the remainder is the value at that digit.
- I applied same logic here.
```C++
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) 
    {

        ListNode *tmp1,*tmp2,*tmp3;
        tmp1=l1;
        tmp2=l2;
    
        ListNode *res;
        int sum=0;
        int carry=0;

        sum=tmp1->val+tmp2->val;
        carry=sum/10;
        sum=sum%10;
        res=new ListNode(sum);
        tmp3=res;
        tmp3->val=sum;
        tmp1=tmp1->next;
        tmp2=tmp2->next;
        while(tmp1!=nullptr && tmp2!=nullptr)
        {
            sum=tmp1->val+tmp2->val + carry;
            carry=sum/10;
            sum=sum%10;
            tmp3->next = new ListNode(sum); // U didnt put new that time
            tmp1=tmp1->next;
            tmp2=tmp2->next;
            tmp3=tmp3->next;
        }
        if(tmp1==nullptr)
        {
            while(tmp2!=nullptr)
            {
                sum=tmp2->val + carry;
                carry=sum/10;
                sum=sum%10;
                tmp3->next = new ListNode(sum);
                tmp2=tmp2->next;
                tmp3=tmp3->next;
            }
        }
        else if(tmp2==nullptr)
        {
            while(tmp1!=nullptr)
            {
                sum=tmp1->val + carry;
                carry=sum/10;
                sum=sum%10;
                tmp3->next = new ListNode(sum);
                tmp1=tmp1->next;
                tmp3=tmp3->next;
            }
        }
        if(carry!=0)
        {
            tmp3->next = new ListNode(carry);
        }
        return res;
    }
};
```
- First I was about to do `tmp3->next=sum;`. Then I realized that `tmp3` would not retrieve all the values because it is pointing to the address of `sum` and not the value.
#### Time Complexity
`O(max(m, n))` where `m`, `n` are the lengths of `l1` and `l2`
#### Space Complexity
`O(max(m, n))`
### Explanation
- Eg: l1 = [2,4,3], l2 = [5,6,4]
- For initializing `res` and make `tmp3` traverse it, a node has to be created first, so the first step is done outside the while loop.
```
 sum=tmp1->val+tmp2->val;
        carry=sum/10;
        sum=sum%10;
        res=new ListNode(sum);
        tmp3=res;
        tmp3->val=sum;
        tmp1=tmp1->next;
        tmp2=tmp2->next;
```
- Now 1. `carry=0`,`sum=7`, `res=[7]`.
- Then inside the loop, similiar logic is applied till either or both `tmp1` and `tmp2` come out of their lists.
```
 while(tmp1!=nullptr && tmp2!=nullptr)
        {
            sum=tmp1->val+tmp2->val + carry;
            carry=sum/10;
            sum=sum%10;
            tmp3->next = new ListNode(sum); // U didnt put new that time
            tmp1=tmp1->next;
            tmp2=tmp2->next;
            tmp3=tmp3->next;
        }
```
- For each iteration
2. `carry=1`,`sum=0`, `res=[7,0]`
3. `carry=0`,`sum=7(+1 carry so 8)`, `res=[7,0,8]`
- The below if statements are used in case the number of digits in `l1` and `l2` are not same. For our example its not needed.
```
if(tmp1==nullptr)
        {
            while(tmp2!=nullptr)
            {
                sum=tmp2->val + carry;
                carry=sum/10;
                sum=sum%10;
                tmp3->next = new ListNode(sum);
                tmp2=tmp2->next;
                tmp3=tmp3->next;
            }
        }
        else if(tmp2==nullptr)
        {
            while(tmp1!=nullptr)
            {
                sum=tmp1->val + carry;
                carry=sum/10;
                sum=sum%10;
                tmp3->next = new ListNode(sum);
                tmp1=tmp1->next;
                tmp3=tmp3->next;
            }
        }
```
- Also, in case the last digits gave a sum greater than 10, this means we would have to create an extra node to `res` to add the remaining carry.
- So the following code is used
```
 if(carry!=0)
        {
            tmp3->next = new ListNode(carry);
        }
```

- Then return `res` (`[7,0,8]`).


### What I Learned
- How to create and initialize values to new nodes in linked list using `new ListNode(value)`.
