[*Delete Node in a BST*](https://leetcode.com/problems/delete-node-in-a-bst/)

Given a root node reference of a BST and a key, delete the node with the given key in the BST. Return the root node reference (possibly updated) of the BST.

### Solution

  - This is a genuinely tricky problem! The hardest part isn't writing the C++, it's discovering the clever strategy: instead of physically rearranging the entire tree when you hit a node with two children, you just replace its value with its inorder successor, and then recursively delete that duplicate successor.

<!-- end list -->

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
    TreeNode* deleteNode(TreeNode* root, int key) 
    {
        if (root == NULL)
            return NULL;

        if (key < root->val)
            root->left = deleteNode(root->left, key);

        else if (key > root->val)
            root->right = deleteNode(root->right, key);

        else
        {
            if (root->left == NULL)
                return root->right;

            if (root->right == NULL)
                return root->left;
            TreeNode* temp;
            temp=root->right;
            while(temp->left!=NULL)
            {
                temp=temp->left;
            }
            root->val=temp->val;
            root->right=deleteNode(root->right, temp->val);
        }
        return root;
    }
};
```

#### Time Complexity

`O(H)` where H is the height of the tree, as we traverse down the tree to find the node and potentially down further to find its successor.

#### Space Complexity

`O(H)` to account for the memory used by the recursive call stack.

### Explanation

  - **Base case and tree navigation:** If the tree is empty (or we don't find the node), we return `NULL`. If the key is smaller or larger than the current root, we traverse left or right recursively. The key here is that the recursive call *returns* the updated subtree root, which we reassign to keep the tree connected.

<!-- end list -->

```cpp
        if (key < root->val)
            root->left = deleteNode(root->left, key);

        else if (key > root->val)
            root->right = deleteNode(root->right, key);
```

  - **Deleting nodes with 0 or 1 child:** When we find the node to delete and it has only one child (or no children), we can easily bypass it by returning its non-null child (or `NULL` if it's a leaf). The parent's recursive assignment catches this returned pointer and links up properly.

<!-- end list -->

```cpp
            if (root->left == NULL)
                return root->right;

            if (root->right == NULL)
                return root->left;
```

  - **Deleting nodes with 2 children:** When the node has *two* children, we find its inorder successor (the smallest value in the right subtree) by taking one step right, then going as far left as possible. We copy that successor's value into our current node to maintain the BST ordering, and then recursively delete the duplicate successor node from the right subtree.

<!-- end list -->

```cpp
            TreeNode* temp;
            temp=root->right;
            while(temp->left!=NULL)
            {
                temp=temp->left;
            }
            root->val=temp->val;
            root->right=deleteNode(root->right, temp->val);
```

### What I Learned

  - **Pointers and Recursion:** A line like `root->right = deleteNode(...)` does two things at once: the recursive call deletes the target node deep down, and the assignment reconnects the parent to whatever updated subtree remains so branches don't get lost.
  - **Inorder Successor Properties:** The successor is guaranteed to be greater than everything in the left subtree and smaller than the other nodes in the right subtree. Crucially, it's guaranteed *not* to have a left child (since we kept moving left to find it), but it *can* have a right child. The standard single-child deletion logic handles this perfectly!
  - **Problem-Solving Intuition:** Solving a problem after seeing its solution is still highly useful as long as you understand *why* it works. Recognizing patterns like this—replacing values rather than physically restructuring whole trees—is exactly how problem-solving intuition develops.
