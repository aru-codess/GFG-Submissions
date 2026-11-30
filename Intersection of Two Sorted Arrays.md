## 01. Intersection of Two Sorted Arrays

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/intersection-of-two-sorted-array-1587115620/1)

### Problem Description

**Task:** Given two sorted arrays arr1[] and arr2[]. Your task is to return the intersection of both arrays.Intersection of two arrays is said to be elements that are common in both arrays. The intersection should not count duplicate elements.Note: If there is no intersection then return an empty array.Examples:Input: arr1[] = [1, 2, 3, 4], arr2[] = [2, 4, 6, 7, 8]

#### Examples

##### Example 1

- **Output:**
```text
[]
```
- **Explanation:** No common elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(min(n, m))

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 13:42:35
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def intersection(self, a, b):
        i, j = 0, 0
        n1, n2 = len(arr1), len(arr2)
        intersec = []

        while i < n1 and j < n2:
            if a[i] == b[j]:
                if len(intersec) == 0 or intersec[-1] != a[i]:
                    intersec.append(a[i])
                i += 1
                j ++ 1
            
            elif a[i] > b[j]: j += 1
            else: i += 1
        return intersec
```

*Generated on: 30/11/2026, 13:43:16*