https://leetcode.com/problems/implement-stack-using-queues/

Implement a last-in-first-out (LIFO) stack using only two queues.
The implemented stack should support all the functions of a normal stack (push, top, pop, and empty).
Implement the MyStack class:

void push(int x) Pushes element x to the top of the stack.
int pop() Removes the element on the top of the stack and returns it.
int top() Returns the element on the top of the stack.
boolean empty() Returns true if the stack is empty, false otherwise.

Notes:
You must use only standard operations of a queue, which means that **only** `push to back`, `peek/pop from front`, `size` and `is empty` operations are valid.
Depending on your language, the queue may not be supported natively. 
You may simulate a queue using a list or deque (double-ended queue) as long as you use only a queue's standard operations.

### Solution
- It took me a while to understand how to do it because it wasnt about just an algorithm but overall designing of functions.
- They mentioned using two queues so that was a major hint.
- `a` and `b` were declared as `queue` so that `pop()` would remove the element from the `front`.
- Else it would work like stack.
- Except the `pop()` function logic other functions were simple.
- I also realized that the predefined `pop()` didnt return the value it removed so to get it I had to use `a.front()` and then `pop` it.
- At first I had created `front` and `back` variables just in case to access elements in the queues.
- After finishing the program I realized that `front` and `back` varibles were not required here because we used the predefined functions.

```C++
class MyStack 
{
protected:
    queue<int> a;
    queue<int> b;
public:
    
    MyStack() 
    {
        
    }
    
    void push(int x) 
    {
        a.push(x);
    }
    
    int pop() 
    {
        int tmp=0;
        int size=a.size();
        for(int i=1;i<size;i++)
        {
            
            b.push(a.front());
            a.pop();
        }
        tmp=a.front();
        a.pop();

        for(int i=1;i<size;i++)
        {
            a.push(b.front());
            b.pop();
        }
        return tmp;
    }
    
    int top() 
    {
        return a.back();
    }
    
    bool empty() 
    {
        if(a.empty())
        {
            return true;
        }
        return false;
    }

};
```
#### Time Complexity
`O(n)` for the `pop()` function, other functions its `O(1)`.
#### Space Complexity
`O(n)`
### Explanation (with testcase tracing)
- eg: Input
["MyStack", "push", "push", "top", "pop", "empty"]
[[], [1], [2], [], [], []]
- First an object is created and the default constructor `Mystack` is called. Nothing much happens here. An empty "Stack" is created.
- Then `1` is pushed.
- Now a=[1]
- Then `2` is pushed
- a=[2,1]
- Elements keep getting added from the left (`back`) side. The right side is `front` from where removal happens.
- Then `top()` is called which should return the recently added element that is `2`, which means we should return the element in `back` of `a`.
- Then `pop()` is called which should remove `2` and return it.
```
int pop() 
    {
        int tmp=0;
        int size=a.size();
        for(int i=1;i<size;i++) //i is not used as index here, jsut for counting iterations. Leave the last element
        {
            
            b.push(a.front());
            a.pop();
        }
        tmp=a.front();
        a.pop();

        for(int i=1;i<size;i++)
        {
            a.push(b.front());
            b.pop();
        }
        return tmp;
    }
```
- Here All the elements of `a` till the `back` position is pushed to queue `b` and then popped from `a`.
- Then remaining element is to be returned so it is stored in a temparory variable `tmp` and then its also popped.
- Then the elements from `b` are pushed back to `a` and `tmp` value is returned.
- Output of `pop()`=`2`,
a=[1]
- Then we check if `a` is empty for which another predefined function `empty()` is called.
- a=[1], not empty so `false` is returned.


### What I Learned
- The predifined function `pop()` from C++ STL doesnt return any value, just removes the element.
- Got the overall understanding of how queue works.
