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

        if(level > ans.size() - 1)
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
- This logic isnt very efficient as some small parts were built out of trial and error.

#### Time Complexity

`O(n)`

#### Space Complexity

`O(n)`

### Explanation (with testcase tracing)

* eg: Input: `root = [3,9,20,null,null,15,7]`

```text
        3
       / \
      9   20
         /  \
        15   7
```

* Start at `3`: `level = 0`

```text
ans = [[3]]
```

* Move to level 1 and add `9` and `20`:

```text
ans = [[3], [9,20]]
```

* Move to level 2 through `20` and add `15` and `7`:

```text
ans = [[3], [9,20], [15,7]]
```

* After recursively processing the children, `level` decreases as the recursion returns back up.

* At this point, the value of `ans` is:

```text
[[3], [9,20], [15,7]]
```

### What I Learned

* A `level` variable can be used to track the depth of a tree during recursion.
* The `level--` must happen **after both left and right subtrees are processed**.
* I also learned that an extra empty vector can accidentally be created when moving to a level that has no nodes.
