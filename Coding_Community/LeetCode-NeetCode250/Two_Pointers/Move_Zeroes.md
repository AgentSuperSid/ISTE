https://leetcode.com/problems/move-zeroes/

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.
Note that you must do this in-place without making a copy of the array.

### Solution

```C++
class Solution {
public:
    void moveZeroes(vector<int>& nums) 
    {
        int end=0;
        //int c=0;
        for(int i=nums.size()-2;i>-1;i--)
        {
            if(nums.size()==0)
            {
                break;
            }
         
            if(nums[i]==0)
            {
                              
                for(int j=i;j<nums.size()-end-1;j++)
                {
                    swap(nums[j], nums[j+1]);
                }
                end=end+1;
                
            }
        }

    }
};
```
- 

### What I Learned
- 
