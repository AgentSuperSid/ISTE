https://leetcode.com/problems/longest-common-prefix/

Write a function to find the longest common prefix string amongst an array of strings.
If there is no common prefix, return an empty string `""`.

### Solution
- Since we had to compare each charecter in a string from a set of strings, I knew we had to use nested loops.

``` C++
class Solution {
public:
    string longestCommonPrefix(vector<string>& strs) 
    {
        string cmn="";
        if(strs.size()==0)
            return cmn;

        char temp;
        int i=0;
        int j=0;
        while(j<strs[0].size())
        {
            temp=strs[0][j];
            for(i=0;i<strs.size();i++)
            {
                if(strs[i][j]==temp)
                {
                    continue;
                }
                else
                {
                    return cmn;
                }
            }
            cmn+=temp;
            j++;
        }
        return cmn;
    }
};
```
- At first I thought we had to arrange the strings based on their size so that j doesnt go out of bounds for any of the strings.
- But the else statement which directly returned the `cmn` value covered it.
- Using the while loop, I set a position to `j` and compared all the charecters in the `j`th position of the strings.
- If the charecters of the strings at that position matched, that charecter was appended to `cmn`, as soon as any condition failed, `cmn` would be returned.
- I did get a thought if we would get an error for comparing parts of strings with char types or if appending char values to strings directly would give an error. But it didnt.

### What I Learned
- You can compare, add/remove a character to/from a string.
