https://leetcode.com/problems/sort-colors/

Given an array `nums` with `n` objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue.
We will use the integers `0`, `1`, and `2` to represent the color red, white, and blue, respectively.
You must solve this problem without using the library's sort function.

### Solution

- I couldnt figure out myself so I looked up for solution online
- Then I realized that I was simply complicating things by just focusing on actual sorting.
- I didnt even see the details properly. The collection consisted only of 0s, 1s and 2s.
- I could have just counted the frequencies and then append them in order to `nums` and return it.
- Then based on this understanding I tried the problem again.

```C++
class Solution {
public:
    void sortColors(vector<int>& nums) 
    {
        int freq[3]= {0,0,0};
        for(int i=0;i<nums.size();i++)
        {
            if(nums[i]==0)
            freq[0]++;
            else if(nums[i]==1)
            freq[1]++;
            else if(nums[i]==2)
            freq[2]++;
        }
        int adder=0;
        for(int i=0;i<nums.size();i++) // I keep forgetting that to get the size of vector its .size() and not .length() or something.
        {
            
            if(i>freq[0]-1)
            {
                adder=1;
            }
            if(i>(freq[0]+freq[1]-1))
            {
                adder=2;
            }
            nums[i]=adder;
        }
    }
};
```

### What I Learned
- See the given information properly and undertand what they are actually asking.
