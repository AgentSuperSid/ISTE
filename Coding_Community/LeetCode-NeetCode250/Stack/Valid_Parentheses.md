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
        char stk[s.size()];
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
                {
                    if(s[i]=='}'&&stk[top]=='{' || s[i]==']'&&stk[top]=='[' || s[i]==')'&&stk[top]=='(')
                    {
                        top--;
                        continue;
                    }
                    else
                    {
                        return false;
                    }
                }
                else
                {
                    return false;
                }
            }
        }
        if(top!=-1)
        {
            return false;
        }
        return true;
    }
};
```
#### Time Complexity
`O(n)` where `n` is size of `s`.
#### Space Complexity
`O(n)`
### Explanation

- eg: s = "(,[,),]"
- We traverse each character in the string `s` using a for loop.
- Below if block checks for opening brackets in `s[i]` and pushes it to `stk`.
```
 if(s[i]=='('||s[i]=='['||s[i]=='{')
            {
                stk[++top]=s[i];
            }
```
- Since `s` here has two opening braces first, they are pushed to `stk`.
- After two iterations, `stk`= `'(','['`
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
- `s[i]` here is `}` and the previous element was `[` not `{`. So it doesnt match with any of the condition. Hence returns `false`.
- But in case all closing braces met their match but there is still an opening bracket that was added at first but didnt close.
- So we check if `stk` is empty with the condition `top!=-1`. If `top`=-1 then `stk` is empty and hence we can return `true`
```
 if(top!=-1) // What if all braces were removed but there is a ( or { or [ remaining. Got pushed but never found pair so never popped.
        {
            return false;
        }
        return true; //All cases were satisfied so by default true.
```
**Final Output:** `false`.
