# Spiral Matrix

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Given an `m x n` `matrix`, return *all elements of the* `matrix` *in spiral order*.

 

Original
Java
 **Example 1:** 

```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]

```

 **Example 2:** 

```
Input: matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]

```

 

 **Constraints:** 

- `m == matrix.length`
- `n == matrix[i].length`
- `1 <= m, n <= 10`
- `-100 <= matrix[i][j] <= 100`

## Solution

**Language:** Java  
**Runtime:** 0 ms (beats 100.00%)  
**Memory:** 42.5 MB (beats 39.86%)  
**Submitted:** 2026-12-27T12:22:11.081Z  

```java
class Solution {
    public List<Integer> spiralOrder(int[][] arr) {
        int n=arr.length,m=arr[0].length;
        int minr=0,maxr=n-1,minc=0,maxc=m-1;
        List<Integer> ans = new ArrayList<>();
        while(minr<=maxr && maxc>=minc){
        for(int i=minc;i<=maxc;i++){
            ans.add(arr[minr][i]);

        }minr++;
        for(int i=minr;i<=maxr;i++){
            ans.add(arr[i][maxc]);
        }maxc--;
        if(maxr>=minr){
        for(int i=maxc;i>=minc;i--){
            ans.add(arr[maxr][i]);
        }maxr--;

        }
        if(maxc>=minc){
        for(int i=maxr;i>=minr;i--){
            ans.add(arr[i][minc]);
        }minc++;
        }
        }
        return ans;

    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/spiral-matrix/)