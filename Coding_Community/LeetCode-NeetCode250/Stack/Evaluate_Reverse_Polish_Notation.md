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
- It was my first stacks question so for some basics I was referring to GfGs
```C++
class Solution {
public:
    int
    evalRPN(vector<string>& tokens) // First stack Q so referred gfg for basics
    {
        int top = -1;
        vector<int> restack(tokens.size()); // Not [tokens.size]
        int pos = 0;                        // Traversing `tokens`
        int temp = 0;
        int a = 0;
        int b = 0;

        // I am assuming here overflow may not be n option. In case In redusing
        // stacksize then ill see.
        while (pos < tokens.size()) {
            if (tokens[pos] != "+" && tokens[pos] != "-" &&
                tokens[pos] != "*" && tokens[pos] != "/") {
                /*
                if(top!=-1)
               {
                   a=restack[top]; // To keep the previous number ready.
               }
               */

                restack[++top] =
                    stoi(tokens[pos]); // =tokens[pos]-"0";
                                       // //atoi(tokens[pos].c_str())
                // b=restack[top];

            } else {
                b = restack[top--];
                a = restack[top--];
                switch (tokens[pos][0]) {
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
                // t1=temp; //
            }
            pos++;
        }

        return restack[top];
    }
};
```
#### Time Complexity
`O()`
#### Space Complexity
`O()`
### Explanation (with testcase tracing)
- 
```

```
- At this point, the value of `the variable to be returned` is ` `.


### What I Learned
- 
