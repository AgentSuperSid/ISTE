[*Valid Parentheses*](https://leetcode.com/problems/valid-parentheses/)

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:
1. Open brackets must be closed by the same type of brackets.
2. Open brackets must be closed in the correct order.
3. Every close bracket has a corresponding open bracket of the same type.

### Solution
- The logic isnt that complex. Its mainly just if-else.
```C++
class Solution 
{
public:
    bool isValid(string s) 
    {
        char stk[s.size()]; //Or u could do vector<char> stk(s.size()); Preffered
        int top=-1;
        for(int i=0;i<s.size();i++)
        {
            if(s[i]=='('||s[i]=='['||s[i]=='{')
            {
                stk[++top]=s[i];
            }
            else
            {
                if(top!=-1)
//This condition because there is a chance that `s` starts with `')'`,`'}'`,`']'`. This wouldnt make top increment and isnt valid in the first place.
                {
                    if(s[i]=='}'&&stk[top]=='{' || s[i]==']'&&stk[top]=='[' || s[i]==')'&&stk[top]=='(')
                    {
                        top--;
                        continue;
                    }
                    else //Meaning somewhere in `s` its like (} or [) etc.
                    {
                        return false;
                    }
                }
                else //top is -1, explanation is there up.
                {
                    return false;
                }
            }
        }
        if(top!=-1) // What if all braces were removed but there is a ( or { or [ remaining. Got pushed but never found pair so never popped.
        {
            return false;
        }
        return true; //All cases were satisfied so by default true.
    }
};
```
#### Time Complexity
`O(n)` where `n` is size of `s`.
#### Space Complexity
`O(n)`
### Explanation

- eg: s = "([)]"
- We traverse each character in the string `s` using a for loop.
- Below if block checks for opening brackets in `s[i]` and pushes it to `stk`.
```
 if(s[i]=='('||s[i]=='['||s[i]=='{')
            {
                stk[++top]=s[i];
            }
```
- If `s[i]` is a closing bracket then the else block runs.
```
   else
            {
                if(top!=-1)
//This condition because there is a chance that `s` starts with `')'`,`'}'`,`']'`. This wouldnt make top increment and isnt valid in the first place.
                {
                    if(s[i]=='}'&&stk[top]=='{' || s[i]==']'&&stk[top]=='[' || s[i]==')'&&stk[top]=='(')
                    {
                        top--;
                        continue;
                    }
                    else //Meaning somewhere in `s` its like (} or [) etc.
                    {
                        return false;
                    }
                }
                else //top is -1, explanation is there up.
                {
                    return false;
                }
            }
```
- 
- At this point, the value of `the variable to be returned` is ` `.


### What I Learned
- 
