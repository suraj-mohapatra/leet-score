```java
class Solution {
    public int maxProfit(int[] prices) {
        int lowestPrice = prices[0];
        int profit = 0;

        for (int i = 0; i < prices.length; i++) {
            if (prices[i] < lowestPrice) {
                lowestPrice = prices[i];
            }

            profit = Math.max(profit, prices[i] - lowestPrice);
        }

        return profit;
    }
}
```