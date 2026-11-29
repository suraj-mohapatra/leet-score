```
class Solution {
    public int missingNumber(int[] nums) {

        int actualSum = 0;
        int rangeSum = nums.length * (nums.length + 1) / 2;

        for (int i = 0; i < nums.length; i++) {

            actualSum = actualSum + nums[i];

        }

        return rangeSum - actualSum;

    }
}
```
