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
- Then I learnt something about Prefix Sum concept.
- By using this during for loop we can just subtract the unwanted part instead of adding all off them.
- The initial adding part is done in the constructor (`NumArray()`)itself because it is only called once.
- In `sumRange()` just subtract the unwanted elements from that sum.
- This is the appropriate solution:
```
class NumArray {
public:
    vector<int> col;
    vector<int> ttl;
    NumArray(vector<int>& nums) 
    {
        ttl.resize(col.size() + 1); // +1 for the extra 0 in the beginning
        ttl[0]=0;
        col=nums;
        for(int i=1;i<=col.size();i++)
        {
            ttl[i]=col[i-1]+ttl[i-1];
        }
    }
    
    int sumRange(int left, int right) 
    {
        int sum=0;
        sum=ttl[right]-ttl[left];
        return sum;
    }
};

/**
 * Your NumArray object will be instantiated and called as such:
 * NumArray* obj = new NumArray(nums);
 * int param_1 = obj->sumRange(left,right);
 */
```

### What I Learned
- Prefix Sum:
- Creating a new array where each element is the sum of the elements before it and itself from the array list.
