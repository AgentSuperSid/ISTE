https://leetcode.com/problems/range-sum-query-immutable/

Given an integer array `nums`, handle multiple queries of the following type:
Calculate the **sum** of the elements of `nums` between indices `left` and `right` inclusive where `left <= right`.

Implement the `NumArray` class:
- `NumArray(int[] nums)` Initializes the object with the integer array `nums`.
- `int sumRange(int left, int right)` Returns the **sum** of the elements of `nums` between indices `left` and `right` **inclusive** (i.e. `nums[left] + nums[left + 1] + ... + nums[right]`).

### Solution
- Took some time to understand the structure of solving because till now I just had to write a code inside a single function.
- Here, even a constructor had to be used.
- Logic wise much wasnt there.
```C++
class NumArray {
public:
    vector<int> col;
    NumArray(vector<int>& nums) 
    {
        col=nums;
    }
    
    int sumRange(int left, int right) 
    {
        int sum=0;
        for(int i=left;i<=right;i++)
        {
            sum+=col[i];
        }
        return sum;
    }
};
```
- I noticed that this solution had a very bad time complexity compared to others.

### What I Learned
- 
