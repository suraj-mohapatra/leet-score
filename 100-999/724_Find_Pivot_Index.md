```java
class Solution {
    public int pivotIndex(int[] nums) {

        int sumTotal = 0;
        int runningLeftSum = 0;

        for (int num : nums) {
            sumTotal += num;
        }

        for (int i = 0; i < nums.length; i++) {

            if (sumTotal - (runningLeftSum + nums[i]) == runningLeftSum) {
                return i;
            }

            runningLeftSum += nums[i];

        }

        return -1;

    }
}
```