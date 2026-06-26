https://leetcode.com/problems/product-of-array-except-self/

Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`.
The product of any prefix or suffix of `nums` is guaranteed to fit in a 32-bit integer.
You must write an algorithm that runs in `O(n)` time and without using the division operation.

### Solution

```C++
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) 
    {
        vector<int> answer;
        answer.resize(nums.size());
        int prefix;
        int suffix;
        prefix=1;
        answer[0]=1;
        for(int i=1;i<nums.size();i++)
        {
            prefix=prefix*nums[i-1];
            answer[i]=prefix;
        }


        suffix=1;
        for(int i=nums.size()-2;i>=0;i--)
        {
            suffix=suffix*nums[i+1];
            answer[i]*=suffix;
        }
        
        return answer;
    }
};
```
- I got the thought of using nested for loop, multiplying all numbers except the number at the current index and add it to `answer` at their resp. indices.
- But that would give `O(n^2)` time complexity.
- It was too hard to come up with an algorithm.
- After referring to online sources I learnt the way to solve it.
- First take a variable `prefix=1` and `answer[0]=1`.
- Then using for loop starting from the second index, keep multiplying the prefix with the `nums`'s value at previous index(`nums[i-1]`) and add it to `answer[i]`.
- Then take `suffix=1`.
- Then again in another for loop staring from one index before end, multiply `suffix` with `nums[i+1]`(The value of nums in the next index).
- Multiply that `suffix` to `answer[i]`.
- Then return `answer`.
