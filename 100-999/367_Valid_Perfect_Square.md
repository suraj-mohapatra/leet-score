```
class Solution {
    public boolean isPerfectSquare(int num) {

        int sqrt = (int) Math.sqrt(num);

        return sqrt * sqrt == num;
    }
}
```

leetcode does not accept this as sqrt method is prohibited.



```
class Solution {
    public boolean isPerfectSquare(int num) {

        int left = 1;
        int right = num;

        while (left <= right) {
            int mid = left + (right - left) / 2; //avoid overflow

            if ((long) mid * mid == num) { //avoid overflow
                return true;
            } else if ((long) mid * mid < num) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return false;
    }
}
```

since integer over flow occurs I chose greater range for mid suared.  