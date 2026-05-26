https://leetcode.com/problems/group-anagrams/

Given an array of strings strs, group the anagrams together. You can return the answer in any order.

### Solution
- Initially I had some idea that in this we are supposed to arrage each string and then group them if the ordered string is same but I wasnt getting how to implement it.
- Later I learnt more about vectors, how it works, the built in functions and how it can be applied in hashmaps.
- Then I tried solving it with that knowledge.
``` C++
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) 
    {
        vector<vector<string>> res;
        if(strs.empty())
            return res;
        unordered_map<string,vector<string>> m;
        string tmp;
        for(int i=0;i<strs.size();i++)
        {
            tmp=strs[i];
            sort(tmp.begin(),tmp.end());
            m[tmp].push_back(strs[i]);
        }
        for(auto a : m)
        {
            res.push_back(a.second);
        }
        return res;
    }
};
```
- Later while looking for more optimal solutions I saw that people used `&a`(as reference) instead of `a` in `for(auto a : m)`.
- Later I learnt that by writing only `a` entire string is copied from `mp` to `a` which isnt needed in this question. So `&a` is a better option.

### What I Learned
- In depth usage of vectors and how they can be applied along with hashmaps.
- Usage of `auto` as datatype.

