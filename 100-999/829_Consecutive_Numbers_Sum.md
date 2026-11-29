```
class Solution {
    public int consecutiveNumbersSum(int n) {

        int ways = 0;
        for (int curr = 1; (curr * (curr + 1)) / 2 <= n; curr++) {

            // curr*x + (curr-1) as per AP
            int rem = (n - (curr * (curr - 1) / 2)) % curr;
            if (rem == 0) {
                ways++;
            }
        }

        return ways;
    }
}
```
