### Solution

* As the function returned a 2D vector, I first created a 2D vector variable `ans`.
* I used a `level` variable to keep track of which level of the tree I was currently on.
* I stored each node's value directly in `ans[level]`.
* Initially, I tried using a separate `temp` vector to store the left and right child values, but realized this wouldn't work because a level can contain more than two nodes.
* I also initially decreased `level` between the left and right recursive calls, which was wrong. The level should only decrease after both subtrees have been processed.

```C++
class Solution {
public:
    vector<vector<int>> ans;
    int level = 0;

    vector<vector<int>> levelOrder(TreeNode* root) 
    {
        if(root == NULL)
            return {};

        if(level == 0)
        {
            ans.push_back({});
            ans[level].push_back(root->val);
        }

        level++;

        if(level > ans.size() - 1 && (root->left!=NULL || root->right!=NULL))
            ans.push_back({});

        if(root->left != NULL)
            ans[level].push_back(root->left->val);

        if(root->right != NULL)
            ans[level].push_back(root->right->val);

        levelOrder(root->left);
        levelOrder(root->right);

        level--;

        return ans;
    }
};
```

#### Time Complexity

`O(n)`

#### Space Complexity

`O(n)`

### Explanation (with testcase tracing)

Input:

```text
root = [3,9,20,null,null,15,7]
```

Tree:

```text
        3
       / \
      9   20
         /  \
        15   7
```

**1. Start at root `3`**

`level = 0`, so the first level is created and `3` is added.

```C++
if(level == 0)
{
    ans.push_back({});
    ans[level].push_back(root->val);
}
```

```text
ans = [[3]]
```

**2. Move to the next level**

```C++
level++;
```

Now `level = 1`.

The next level doesn't exist yet, so it is created:

```C++
if(level > ans.size() - 1)
    ans.push_back({});
```

Then `9` and `20` are added to level 1:

```C++
if(root->left != NULL)
    ans[level].push_back(root->left->val);

if(root->right != NULL)
    ans[level].push_back(root->right->val);
```

```text
ans = [[3], [9,20]]
```

**3. Recursively process the children**

```C++
levelOrder(root->left);
levelOrder(root->right);
```

When processing `20`, `level` becomes `2`, so a new level is created and `15` and `7` are added.

```text
ans = [[3], [9,20], [15,7]]
```

**4. Return back up the tree**

After both recursive calls finish:

```C++
level--;
```

This brings `level` back to the previous depth.

At this point, the value of `ans` is:

```text
[[3], [9,20], [15,7]]
```

### What I Learned

* A `level` variable can track the depth of a tree during recursion.
* `ans[level]` can be used to store all nodes belonging to the same level.
* `level--` should happen **after both left and right subtrees are processed**.
* I learned why an extra empty `[]` can appear when creating a level before knowing whether that level actually contains a node.
