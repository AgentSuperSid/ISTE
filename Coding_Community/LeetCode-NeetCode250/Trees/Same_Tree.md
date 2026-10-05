[Same Tree](https://leetcode.com/problems/same-tree/)

Given the roots of two binary trees p and q, write a function to check if they are the same or not.
Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

### Solution
- I just tried one step at a time and saw what was wrong with the logic and rewrote the logic.
- It didnt take much time to come to this solution.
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
- Then after looking for other solutions I found out this part of my code
```
 else if(p==NULL && q!=NULL || p!=NULL && q==NULL)
```
the condition part could be replaced with just `p==NULL || q==NULL`.
- Also on further tracing I realised that the final `return true;` code I had written just in case, was not needed as it is not reachable at any case.

#### Time Complexity
`O(n)`
#### Space Complexity
`O(n)`
### Explanation (with testcase tracing)
- eg: Input: p = [1,2,3], q = [1,2,3]
- We start at the root nodes of both trees. `p` is `1` and `q` is `1`.
- Neither `p` nor `q` is `NULL`, so we move to the next condition.
- `p->val == q->val`, because `1 == 1`.
```
if(p->val==q->val)
{
    return isSameTree(p->left,q->left)&&isSameTree(p->right,q->right);
}
```
- So we recursively compare the left nodes of `p` and `q`.
- We are now at `p=2` and `q=2`.
- Again, neither is `NULL` and `p->val == q->val`, because `2 == 2`.
- So we recursively compare their left nodes.
```
isSameTree(p->left,q->left)
```
- Both left nodes are `NULL`.
- Therefore, this condition is `true`:
```
if(p==NULL && q==NULL)
    return true;
```
- It returns `true` back to the recursion at `2`.
- Now we compare the right nodes of `2`.
- Both right nodes are also `NULL`, so again it returns `true`.
- Therefore, for node `2`:
```
return true && true;
```
So the comparison of the left subtrees of `1` returns `true`.
Now we compare the right nodes of `1`.
We are at `p=3` and `q=3`.
Neither is `NULL`, and` p->val == q->val`, because `3 == 3`.
We compare their left nodes. Both are `NULL → true`.
We compare their right nodes. Both are `NULL → true`.
Therefore, for node `3`:
```
return true && true;
```
- So the comparison of the right subtrees of `1` also returns `true`.
- Finally, we return to the root node `1`:
```
return true && true;
```
- So the entire tree is same.
Output=`True`


### What I Learned
- How we can compare two trees node by node by returning with `&&` condition for the respective nodes.
