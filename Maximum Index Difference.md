## 01. Maximum Index Difference

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-index-1587115620/1)

### Problem Description

**Task:** Given an array arr[] of non-negative integers, return the maximum difference between two indices j and i (i.e., j - i) such that i ≤ j and arr[i] ≤ arr[j].Examples:Input: arr[] = [1, 10]

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** The pair of indices i = 1 and j = 7 satisfies the condition: arr[1] ≤ arr[7] (i.e., 8 ≤ 33). The difference is 7 - 1 = 6, which is the maximum possible.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-03 00:23:18
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int maxIndexDiff(int[] arr) {
        int n = arr.length;

        int[] leftMin = new int[n];
        int[] rightMax = new int[n];

        leftMin[0] = arr[0];

        // Build prefix minimum array
        for (int i = 1; i < n; i++) {
            leftMin[i] = Math.min(leftMin[i - 1], arr[i]);
        }

        rightMax[n - 1] = arr[n - 1];

        // Build suffix maximum array
        for (int j = n - 2; j >= 0; j--) {
            rightMax[j] = Math.max(rightMax[j + 1], arr[j]);
        }

        int i = 0, j = 0;
        int maxDiff = 0;

        // Two pointer approach
        while (i < n && j < n) {

            if (leftMin[i] <= rightMax[j]) {
                maxDiff = Math.max(maxDiff, j - i);
                j++;
            } else {
                i++;
            }
        }

        return maxDiff;
    }
}
```

*Generated on: 03/01/2027, 00:23:48*