[Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/)

Given the root of a binary tree, return the postorder traversal of its nodes' values.

### Solution
- it was same as the previous problem I solved(Inorder traversal) so I could do it quick.
```cpp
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
    vector<int> ans;
    vector<int> postorderTraversal(TreeNode* root) 
    {
        if(root==NULL)
        return {};
        
        postorderTraversal(root->left);
        postorderTraversal(root->right);
        ans.push_back(root->val);

        return ans;

    }
};
```
#### Time Complexity
`O(n)`
#### Space Complexity
`O(n)`
### Explanation
- eg: Input: `root = [1,null,2,3]`
- The input is in preorder traversal. We should convert it to **postorder traversal**.
- First, we are at `1`. We check its left node, which is `NULL`.
- So this recursion returns back to `1`.
- Now we check the right node. Which is `2`.
- Then we check the left node of `2`, which is `3`.

```
postorderTraversal(root->left);
```
- Now we are at 3. We check its left node, which is NULL, and then its right node, which is also NULL.
- Since both left and right are done, 3 gets appended because we have reached:
```
ans.push_back(root->val);
```
`ans={3}`
- Now the recursion goes back to 2.
- Its left subtree is finished, and it has no right node, so 2 gets appended.
```
ans.push_back(root->val);
```
`ans={3,2}`
- Now the recursion goes back to 1.
- Its left subtree was already NULL, and its right subtree (2 → 3) is completely finished.
- So now 1 gets appended.
```
ans.push_back(root->val);
```
`ans={3,2,1}`
- Both left and right subtrees of 1 are finished, so the recursion ends and returns ans.
- Therefore, the postorder traversal is `{3,2,1}`.

### What I Learned
- Postorder traversal of binary tree.
