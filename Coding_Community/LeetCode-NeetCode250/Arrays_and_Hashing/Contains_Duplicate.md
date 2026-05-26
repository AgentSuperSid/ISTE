https://leetcode.com/problems/contains-duplicate/

Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.

### Your Solution:

``` C++
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) 
    {
        if(nums.size()==0)
            return false;
        unordered_map<int,int> dict;
        for(int i=0;i< nums.size();i++)
        {
            if(dict[nums[i]]==1)
                return true;
            else
                dict[nums[i]]++;
        }
        return false;
    }
};
```
