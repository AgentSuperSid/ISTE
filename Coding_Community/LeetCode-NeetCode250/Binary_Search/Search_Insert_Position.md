https://leetcode.com/problems/search-insert-position/

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.
You must write an algorithm with `O(log n)` runtime complexity.

### Solution
- Since there is a `O(log n)` runtime complexity constraint, normal linear search cant be used. Hence binary search is used.
```C++
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) 
    {
        if(nums.size()==0)
        {
            return 0;
        }   
        int beg=0;
        int end=nums.size()-1;
        int mid=end-(end-beg)/2;
        while(beg<=end)
        {
            if(nums[mid]==target)
            {
                return mid;
            }
            else if(nums[mid]<target)
            {
                beg=mid+1;
            }
            else if(nums[mid]>target)
            {
                end=mid-1;
            }
            mid=end-(end-beg)/2;
        }
        end=end+1;
        return end;
    }
};
```
- `mid=end-(end-beg)/2` was made just to avoid overflow while storing the number in `mid`. Not required here.
- In case the number was not found, the position of the number would occur between the numbers at `beg` and `end` positions.
- So I just returned the position next of `end` in case that happened..
