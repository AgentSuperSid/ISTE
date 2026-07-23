[Design Circular Queue](https://leetcode.com/problems/design-circular-queue/)

Design your implementation of the circular queue. The circular queue is a linear data structure in which the operations are performed based on FIFO (First In First Out) principle, and the last position is connected back to the first position to make a circle. It is also called "Ring Buffer".
One of the benefits of the circular queue is that we can make use of the spaces in front of the queue. In a normal queue, once the queue becomes full, we cannot insert the next element even if there is a space in front of the queue. But using the circular queue, we can use the space to store new values.

Implement the `MyCircularQueue` class:
- `MyCircularQueue(k)` Initializes the object with the size of the queue to be `k`.
- `int Front()` Gets the front item from the queue. If the queue is empty, return `-1`.
- `int Rear()` Gets the last item from the queue. If the queue is empty, return `-1`.
- `boolean enQueue(int value)` Inserts an element into the circular queue. Return `true` if the operation is successful.
- `boolean deQueue()` Deletes an element from the circular queue. Return `true` if the operation is successful.
- `boolean isEmpty()` Checks whether the circular queue is empty or not.
- `boolean isFull()` Checks whether the circular queue is full or not.
You must solve the problem without using the built-in queue data structure in your programming language.

### Solution
- Since they we would get the size beforehand we could do it using vectors(Arrays). But for learning purpose I used linked list
- Since here the `Node` class was predefined by them I had to do this myself which was needed to create new objects as nodes for the linked list as you add them.
- Usually the class is predefined and the nodes are called automatically in usual leetcode questions so I was forgetting some basic syntax like while creating new object node
`Node* node = new Node(value);` I would forget the `*`.
- 
```C++
class Node
{
public:
    int val;
    Node* next;
    Node(int val)
    {
        this->next=nullptr;
        this->val=val;
    }

};
class MyCircularQueue {
public:
    int size=0;
    int counter=0;


    Node* front;
    Node* back;
    MyCircularQueue(int k)
    {
        size=k;
        back=front=nullptr;
    }


    bool enQueue(int value) 
    {
    Node* node = new Node(value);       
        if(counter==size)
        {
            return false;
        }
        
        node->val=value;
        if(back==nullptr)
        {
            front=node;
            back=node;
        }
        else
        {
            back->next=node;
            back=back->next;
        }
        
        counter++;        
        return true;
    }
    
    bool deQueue() 
    {
        if(counter==0)
        {
            return false;
        }
        
           
        front=front->next;
            counter--;
        if(counter==0)
        {
            back=front=nullptr;
        }

        
        return true;
    }
    
    int Front()
    {
        if(counter==0)
            return -1;
        return front->val;
    }
    
    int Rear() 
    {
        if(counter==0)
            return -1;
        return back->val;
    }
    
    bool isEmpty() 
    {
        if(counter==0)
        {
            return true;
        }
        return false;
    }
    
    bool isFull() 
    {
        if(counter==size)
        {
            return true;
        }
        return false;
    }
};
```
- Later I realized that since we were provided before hand the size I didnt have to delink the nodes in the `dequeue` operation.
- What they wanted us to do was `enqueue` the nodes, make the linked list circular and just move the `front` and `back` pointers to access the required nodes.
- I didnt do it circular.
- My way simply made things more complicated.
#### Time Complexity
`O(1)`
#### Space Complexity
`O(k)` where `k` is the maxsize of the linked list
### Explanation (with testcase tracing)
- eg: Input
["MyCircularQueue", "enQueue", "enQueue", "enQueue", "enQueue", "Rear", "isFull", "deQueue", "enQueue", "Rear"]
[[3], [1], [2], [3], [4], [], [], [], [4], []]
-  A class `Node` is created to make new nodes for our linked list.
```
class Node
{
public:
    int val;
    Node* next;
    Node(int val)
    {
        this->next=nullptr;
        this->val=val;
    }

};
```
- First the constructor of `MyCircularQueue` is called and the size is given as parameter `k`. Here its value is **3**.
- The value of `k` is stored in `size` variable.
- `back` pointer is from where new nodes are added to the queue.
- `front` pointer is from where the nodes are removed.
- `counter` is used to keep track of how many nodes are in the linked list and also used to check of the list is full or empty.
- `enQueue` is called to add `1` to the linked list.
```
bool enQueue(int value) 
    {
    Node* node = new Node(value);       
        if(counter==size) //In case the size is full.
        {
            return false;
        }
        
        node->val=value;
        if(back==nullptr) // To give front and back a starting point
        {
            front=node;
            back=node;
        }
        else
        {
            back->next=node; // Adding the node to the linked list at back
            back=back->next; // Shifting the back pointer
        }
        
        counter++;
           // front->next=back; //For making the linked list circular but later removed this.
        
        return true;
    }
```
- Now the linked list : [1] , counter=1 , output=`true`
- Again `enQueue` is called to add `2`. Similiar procedure is followed
- linked list : [1,2] , counter=2 , output=`true`
- Again `enQueue` is called to add `3`.
- linked list : [1,2,3] , counter=3 , output=`true`
- `enQueue` is called again but `counter`==`size` which means the size is full so new node cannot be added so `false` is returned.
- Next `Rear()` is called so the value of the node at `back` is returned.
```
int Rear() 
    {
        if(counter==0)
            return -1;
        return back->val;
    }
```
- Output=`3`.
- `isFull()` is called. Since `counter`==`size`, it will return `true`.
- Output=`true`
- Now `deQueue()` is called, so the node at `front`(with value 1) is removed.
- linked list : [2,3] , counter=2 , output=`true`
- `enQueue()` is called to add `4`.
- linked list : [2,3,4] , counter=2 , output=`true`
- `Rear()` is called.
- output=`4`.


### What I Learned
- I got a better understanding of nodes and linking/delinking and traversing of pointers.
- To understand the questions more properly.
