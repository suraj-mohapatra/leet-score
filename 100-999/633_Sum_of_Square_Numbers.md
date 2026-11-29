```
class Solution {
    public boolean judgeSquareSum(int c) {

        for (int i = 0; i <= (int) Math.sqrt(c); i++) {
            double sqrts = Math.sqrt(c - i * i);

            if (sqrts - (int) sqrts == 0) {
                return true;
            }
        }

        return false;
    }
}
```
