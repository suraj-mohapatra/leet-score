```
class Solution {
    public int minimumBuckets(String hamsters) {
        int food = 0;

        for (int i = 0; i < hamsters.length();) {
            if (hamsters.charAt(i) == 'H') {
                if (i + 1 < hamsters.length() && hamsters.charAt(i + 1) == '.') {
                    food++;
                    i += 3;
                } else if (i - 1 >= 0 && hamsters.charAt(i - 1) == '.') {
                    food++;
                    i++;
                } else {
                    return -1;
                }
            } else {
                i++;
            }
        }

        return food;
    }
}
```