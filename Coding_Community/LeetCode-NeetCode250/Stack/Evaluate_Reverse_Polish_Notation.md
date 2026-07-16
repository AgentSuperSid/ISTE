[*Evaluate Reverse Polish Notation*](https://leetcode.com/problems/evaluate-reverse-polish-notation/)

You are given an array of strings tokens that represents an arithmetic expression in a Reverse Polish Notation.
Evaluate the expression. Return an integer that represents the value of the expression.

Note that:

The valid operators are '+', '-', '*', and '/'.
Each operand may be an integer or another expression.
The division between two integers always truncates toward zero.
There will not be any division by zero.
The input represents a valid arithmetic expression in a reverse polish notation.
The answer and all the intermediate calculations can be represented in a 32-bit integer.

### Solution
- It was my first stacks question so for some basics I was referring to GfGs.
- I first thought of using `t1` instead of `a` and directly access the elements as `restack[top--]` instead of `b`.
- But it would make things a bit complicated to understand and fix.
- Also I was getting error at first for `restack[++top] = stoi(tokens[pos]);`.
- I later understood that it was due to some other issue in while loop condition where I had written `pos <= tokens.size()`.
- It would try to access positions outside `tokens`, that was garbage values which `stoi()` functions was not understanding.

```C++
class Solution {
public:
    int
    evalRPN(vector<string>& tokens)
    {
        int top = -1;
        vector<int> restack(tokens.size());
        int pos = 0;
        int temp = 0;
        int a = 0;
        int b = 0;

        while (pos < tokens.size())
        {
            if (tokens[pos] != "+" && tokens[pos] != "-" &&
                tokens[pos] != "*" && tokens[pos] != "/")
            {
                restack[++top] = stoi(tokens[pos]);
            }
            else
                {
                    b = restack[top--];
                    a = restack[top--];
                    switch (tokens[pos][0])
                    {
                        case '+':
                            temp = a + b;
                            break;
                        case '-':
                            temp = a - b;
                            break;
                        case '*':
                            temp = a * b;
                            break;
                        case '/':
                            temp = a / b;
                    }
                    restack[++top] = temp;
                }    
            pos++;
        }

        return restack[top];
    }
};
```
#### Time Complexity
`O(n)` Where `n` is size of `tokens`.
#### Space Complexity
`O(n)`
### Explanation
eg: tokens = ["2","1","+","3","*"]
- `pos` was used to traverse `tokens` using a while loop.
- The below code is used to check if the string was a number. If yes then it would be pushed to our stack `restack`.
```
 if (tokens[pos] != "+" && tokens[pos] != "-" &&
                tokens[pos] != "*" && tokens[pos] != "/")
            {
                restack[++top] = stoi(tokens[pos]);
            }
```
- So after 2 loops `restack`=[2,1]
- Then `+` comes, so the else block runs.
```
 else
                {
                    b = restack[top--];
                    a = restack[top--];
                    switch (tokens[pos][0])
                    {
                        case '+':
                            temp = a + b;
                            break;
                        case '-':
                            temp = a - b;
                            break;
                        case '*':
                            temp = a * b;
                            break;
                        case '/':
                            temp = a / b;
                    }
                    restack[++top] = temp;
                }
```
- The top two elements in `restack` is popped and stored in `a` and `b`.
- Then using switch case the respective operation is performed and the result is pushed back to `restack`.
- `pos++` is to go to the next element in `tokens`.
- Now `restack`=[3]
- Then next is a number (`3`) so its pushed into `restack`.
- `restack`=[3,3]
- Next comes `*` so `3` and `3` are popped and their product (`9`) is pushed back to `restack`.
- `restack`=[9]
- Now `pos` value in the next iteration is greater than `tokens.size()` so the program comes out of the while loop.
- The remaining value in `restack` (`[9]`) is the result so it is returned.
- So the output is `9`.


### What I Learned
- `atoi(ch)` - To convert character to integer.
- `stoi(str)` - To conver string to integer.
