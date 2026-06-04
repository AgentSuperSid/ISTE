https://leetcode.com/problems/top-k-frequent-elements/

Given an integer array `nums` and an integer `k`, return the k most frequent elements. You may return the answer in any order.

### Solution
- I knew immediately that we had to create a map and for each number as key, its value should contain the frequency of their occurances.
- The problem was that I didnt know how to sort that data with respect to the values.
- First I thought if it was possible to reverse the map- Switch the keys with their values using another unordered map.
- It was possible but it wouldnt work if numbers had same frequencies because flipping that would create duplicate keys which is not possible for mapping.
- So I Created a temperory vector variable `tmp` to store the set of pairs and then arranged the pairs in descending order wrt their values using lambda function.
- Then since we only needed the keys in the pairs of first k pairs, another vector `res` was made to store the keys.

``` C++
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) 
    {
        unordered_map<int,int> mp;
        for(auto &a:nums)
        {
            mp[a]++;
        }
         vector<pair<int,int>> tmp;
        for(auto &a:mp)
        {
            tmp.push_back(a);
        }
        sort(tmp.begin(),tmp.end(), [](pair<int,int> &a , pair<int,int> &b)
             {
                return a.second>b.second;
             }
            );

        int i=0;
        vector<int> res;
        for(auto t:tmp)
        {
            res.push_back(t.first);
            i++;
            if(i==k)
                break;
        }
        return res;
        
    }
};
```

### What I Learned
- Lambda function and its usage.
- Storing, accessing and sorting of pairs with personalized conditions using `sort()` and other vector operations.
