## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 10:00:56
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int subarrayRanges(int[] arr) {
        int n = arr.length;
        long maxSum = 0;
        long minSum = 0;

        java.util.Stack<Integer> st = new java.util.Stack<>();

        // Sum of subarray maximums
        for (int i = 0; i <= n; i++) {
            while (!st.isEmpty() &&
                   (i == n || arr[st.peek()] < arr[i])) {

                int mid = st.pop();
                int left = st.isEmpty() ? -1 : st.peek();

                maxSum += (long) arr[mid] *
                          (mid - left) * (i - mid);
            }
            st.push(i);
        }

        st.clear();

        // Sum of subarray minimums
        for (int i = 0; i <= n; i++) {
            while (!st.isEmpty() &&
                   (i == n || arr[st.peek()] > arr[i])) {

                int mid = st.pop();
                int left = st.isEmpty() ? -1 : st.peek();

                minSum += (long) arr[mid] *
                          (mid - left) * (i - mid);
            }
            if (i < n) st.push(i);
        }

        return (int)(maxSum - minSum);
    }
}
```

*Generated on: 28/12/2026, 10:01:26*