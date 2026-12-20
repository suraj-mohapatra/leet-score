```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public String findValidPair(String s) {
        Map<Character, Integer> map = new HashMap<>();

        for (char ch : s.toCharArray()) {
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        for (int i = 0; i < s.length() - 1; i++) {
            if (s.charAt(i) != s.charAt(i + 1)) {
                if (map.get(s.charAt(i)) == s.charAt(i) - '0' &&
                    map.get(s.charAt(i + 1)) == s.charAt(i + 1) - '0') {

                    return "" + s.charAt(i) + s.charAt(i + 1);
                }
            }
        }

        return "";
    }
}
```