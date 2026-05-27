https://leetcode.com/problems/top-k-frequent-elements/

Given an integer array `nums` and an integer `k`, return the k most frequent elements. You may return the answer in any order.

### Solution
- I knew immediately that we had to create a map and for each number as key, its value should contain the frequency of their occurances.
- The problem was that I didnt know how to sort that data with respect to the values.
- First I thought if it was possible to reverse the map- Switch the keys with their values using another unordered map.
- It was possible but it wouldnt work if numbers had same frequencies because flipping that would create duplicate keys which is not possible for mapping.
- 

``` C++

```

### What I Learnred

