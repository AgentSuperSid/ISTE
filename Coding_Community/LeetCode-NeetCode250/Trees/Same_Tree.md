[Same Tree](https://leetcode.com/problems/same-tree/)

Given the roots of two binary trees p and q, write a function to check if they are the same or not.
Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

### Solution
- I just tried one step at a time and saw what was wrong with the logic and rewrote the logic.
- 
```C++
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    bool isSameTree(TreeNode* p, TreeNode* q) 
    {
        if(p==NULL && q==NULL)
            return true;
        else if(p==NULL && q!=NULL || p!=NULL && q==NULL)
            return false;
        if(p->val==q->val)
        {
            return isSameTree(p->left,q->left)&&isSameTree(p->right,q->right);
        }
        else
        {
            return false;
        }
       return true;

    }
};
```
#### Time Complexity
`O(n)`
#### Space Complexity
`O(n)`
### Explanation (with testcase tracing)
- eg: 
- 
```

```
- At this point, the value of `the variable to be returned` is ` `.


### What I Learned
- How we can compare two trees node by node by returning with `&&` condition for the respective nodes.
