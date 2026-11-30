## 01. Union of 2 Sorted Arrays

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1)

### Problem Description

**Task:** Given two sorted arrays a[] and b[], where each array may contain duplicate elements , the task is to return the elements in the union of the two arrays in sorted order. Union of two arrays can be defined as the set containing distinct elements that are present in either of the arrays.Examples:Input: a[] = [1, 2, 3, 4, 5], b[] = [1, 2, 3, 6, 7]Output: [1, 2, 3, 4, 5, 6, 7]Explanation: Distinct elements including both the arrays are: 1 2 3 4 5 6 7.Input: a[] = [2, 2, 3, 4, 5], b[] = [1, 1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2]
```
- **Explanation:** Distinct elements including both the arrays are: 1 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 13:14:54
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def findUnion(self, arr1, arr2):
        i, j = 0, 0
        n, m = len(arr1), len(arr2)
        union = []

        while i < n and j < m:
            # Skip duplicates in arr1
            if i > 0 and arr1[i] == arr1[i - 1]:
                i += 1
                continue
            # Skip duplicates in arr2
            if j > 0 and arr2[j] == arr2[j - 1]:
                j += 1
                continue

            if arr1[i] < arr2[j]:
                union.append(arr1[i])
                i += 1
            elif arr1[i] > arr2[j]:
                union.append(arr2[j])
                j += 1
            else:
                # Elements are equal; add once and move both pointers
                union.append(arr1[i])
                i += 1
                j += 1

        # Add remaining elements from arr1
        while i < n:
            if i == 0 or arr1[i] != arr1[i - 1]:
                union.append(arr1[i])
            i += 1

        # Add remaining elements from arr2
        while j < m:
            if j == 0 or arr2[j] != arr2[j - 1]:
                union.append(arr2[j])
            j += 1

        return union
```

*Generated on: 30/11/2026, 13:17:25*