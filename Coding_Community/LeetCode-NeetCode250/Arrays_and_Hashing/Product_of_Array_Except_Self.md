https://leetcode.com/problems/product-of-array-except-self/

Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`.
The product of any prefix or suffix of `nums` is guaranteed to fit in a 32-bit integer.
You must write an algorithm that runs in `O(n)` time and without using the division operation.

### Solution

```C++

```
- I got the thought of using nested for loop, multiplying all numbers except the number at the current index and add it to `answer` at their resp. indices.
- But that would give `O(n^2)` time complexity.
- It was too hard to come up with an algorithm.
