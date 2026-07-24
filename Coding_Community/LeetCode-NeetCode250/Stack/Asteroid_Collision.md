[Asteroid Collision](https://leetcode.com/problems/asteroid-collision/)

We are given an array `asteroids` of integers representing asteroids in a row. The indices of the asteroid in the array represent their relative position in space.
For each asteroid, the absolute value represents its size, and the sign represents its direction (positive meaning right, negative meaning left). Each asteroid moves at the same speed.
Find out the state of the asteroids after all collisions. If two asteroids meet, the smaller one will explode. If both are the same size, both will explode. Two asteroids moving in the same direction will never meet.
 

### Solution
- 
```C++

```
#### Time Complexity
`O()`
#### Space Complexity
`O()`
### Explanation (with testcase tracing)
- eg: 
- 
```

```
- At this point, the value of `the variable to be returned` is ` `.


### What I Learned
- If you are using a variable to remember some previous element then there is a high chance you are doing something wrong unless its a linked list.
- In my onld code I used `prev` to remember some element which was leading to a lot of complication.
- When you get confused to wether to start from 0 index or n-1 index just check if you require some variable to remember previous elements.
- If so then there is a chance you should do it the other way. This was my code before starting from scratch(spent 3 hrs on).

```
class Solution {
public:
    vector<int> asteroidCollision(vector<int>& asteroids) 
    {
        int size;
        int top,prev;
        prev=-1;
        vector<int> buffer;
        buffer.resize(asteroids.size());
        size=asteroids.size();
        top=size-1;
        int tp2=-1;
        if(size==0 || size==1)
        {
            return asteroids;
        }
        for(int i=size-1;i>0;i--)
        {
            if(asteroids[i]<0 && asteroids[i-1]>-1)
            { 
                if(abs(asteroids[i])>asteroids[i-1])  //I forgot it was abs() to get absolute.
                {
                    asteroids[i-1]=asteroids[i];
                    top--;
                    //i++;
                }
                else if(abs(asteroids[i])==asteroids[i-1])
                {
                    top-=2;
                    i--;
                    if(prev!=-1)
                    {
                        if(abs(asteroids[prev])>asteroids[i])
                        {
                            asteroids[i]=asteroids[prev];
                            i--;
                            //top--;
                        }
                        else if(abs(asteroids[prev])==asteroids[i])
                        {
                            i--;
                            //top--;
                        }
                    }
                }
                else
                {
                    
                    top=top-2; //You did just top-2; Silly mistake.
                    i--;
                    if(prev!=-1)
                    {
                        if(abs(asteroids[prev])>asteroids[i])
                        {
                            asteroids[i]=asteroids[prev];
                        }
                        else if(abs(asteroids[prev])==asteroids[i])
                        {
                            i--;
                        }
                    }
                    
                    if(asteroids[i]>-1)
                    {
                        buffer[++tp2]=asteroids[i];
                    }
                    
                }
            }
            else
            {
                if(asteroids[i]>-1)
                {
                    buffer[++tp2]=asteroids[i];
                    top--;
                }
                else
                {
                    prev=i;
                    if(asteroids[i]>0)
                    {
                        top--;
                    }
                    
                }
                
            }
        }
        while(tp2!=-1)
        {
            asteroids[++top]=buffer[tp2--];
        }
        asteroids.resize(top+1);

        return asteroids;
    }
};
```
