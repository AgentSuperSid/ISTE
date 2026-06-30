https://leetcode.com/problems/merge-sorted-array/

You are given two integer arrays nums1 and nums2, sorted in non-decreasing order, and two integers m and n, representing the number of elements in nums1 and nums2 respectively.
Merge nums1 and nums2 into a single array sorted in non-decreasing order.
The final sorted array should not be returned by the function, but instead be stored inside the array nums1. 
To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged, and the last n elements are set to 0 and should be ignored. 
nums2 has a length of n.

### Solution

```C++
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) 
    {
        int i=m+n-1;
        int j=m-1;
        int k=n-1;
        {
            while(j>=0 && k >=0)
            {
                if(nums1[j]>=nums2[k])
                {
                    nums1[i]=nums1[j--];
                }
                else
                {
                    nums1[i]=nums2[k--];
                }
                i--;
            }
            while(k>=0)
            {
                nums1[i]=nums2[k--];
                i--;
            }
        }
    }
};
```
- The first solution I tried, I started adding the numbers in ascending order to a temp variable and then initialized that value to `nums1`.
- But By doing that a lot of `if-else` cases would pop up like in case `nums2` was empty, and having to do two more while loops in case either of the vecotrs to fill up later.
- Also instead of using `m` and `n` I was using `nums1.size()` in many places which was also complicating things.
- So I tried starting from last.
- In case `nums1` all elements are covered then the other `while` loop will add the `nums2` values.
- If `nums2` all elements are covered then anyways by default `nums1` has its elements so its fine.
