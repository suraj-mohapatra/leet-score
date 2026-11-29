```
class Solution {
    public int mySqrt(int x) {

        int left = 1;
        int right = x;

        while (left <= right) {

            int mid = left + (right - left) / 2;

            if ((long) mid * mid == x) {
                return mid;
            } else if ((long) mid * mid < x) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return right;

    }
}
```

think once again why i returned right but not left -1.
think of number 8 or bigger number
