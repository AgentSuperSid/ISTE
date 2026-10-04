[Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/?envType=problem-list-v2&envId=dvvcjvwt)

Given the root of a binary tree, return the inorder traversal of its nodes' values.

### Solution
- Inorder traversal basic logic I knew, but I was struggling to find a way to save the values.
- In my mind I thought we had to somehow return the value by value or something and simply making thigs complicated.
- Then I just used a vector variable.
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
    vector<int> ans;
    int n=0;
    vector<int> inorderTraversal(TreeNode* root) 
    {

        
        if(root==NULL)
        {
            return {}; //The only way.
        }
        
        inorderTraversal(root->left);
        ans.resize(++n);
        ans[n-1]=root->val;
        inorderTraversal(root->right);
        return ans;
    }
};
```
#### Time Complexity
`O(n)`
#### Space Complexity
`O(n)`
### Explanation
- eg: Input: root = [1,null,2,3]
- The input is in preorder traversal. We should convert to inorder traversal.
- First, we are at 1. Next value is the left node, which is NULL.
- So it goes back to 1 (root) . This is appended to `ans`.
- `ans={1}`
- Now we check the right node.  Which is 2. Then check the left node, which is 3.
- Then there is no left node for 3, so next 3 gets appended cuz its the root in this recursion step.
- `ans={1,3}`
- Now 2 gets appeneded as it is the root node in this recursion step.
- `ans={1,3,2}`.
- 2 Doesnt have any right node, so the recursion leads back to the first recursion and returns `ans`



### What I Learned
- Inorder traversal of binary tree.
