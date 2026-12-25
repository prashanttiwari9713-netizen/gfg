## 01. Nth Term of Product Sequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 11:59:44
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int findNthTerm(int n, int[] arr) {
        long mod = 1000000007L;
        int k = arr.length;

        long[] dp = new long[n + 1];

        for (int i = 0; i < k; i++) {
            dp[i] = arr[i] % mod;
        }

        long product = 1;

        for (int i = 0; i < k; i++) {
            product = (product * dp[i]) % mod;
        }

        for (int i = k; i <= n; i++) {
            dp[i] = product;

            product = (product * dp[i]) % mod;

            long inverse = modInverse(dp[i - k], mod);
            product = (product * inverse) % mod;
        }

        return (int) dp[n];
    }

    private long modInverse(long a, long mod) {
        return power(a, mod - 2, mod);
    }

    private long power(long a, long b, long mod) {
        long result = 1;

        while (b > 0) {
            if ((b & 1) == 1) {
                result = (result * a) % mod;
            }

            a = (a * a) % mod;
            b >>= 1;
        }

        return result;
    }
}
```

*Generated on: 25/12/2026, 12:00:16*