See the question carefully and undertand the meaning clearly.

```
class Solution {
    public boolean isPrefixString(String s, String[] words) {

        StringBuilder sb = new StringBuilder();

        for (String word : words) {
            sb.append(word);

            if (s.equals(sb.toString())) {
                return true;
            }
        }
        
        return false;

    }
}
```

s = "a";
words = ["aa", "aaaa", "banana"];

for this case my original 3 pointer appraoch failed which was

```
   class Solution {
    public boolean isPrefixString(String s, String[] words) {

        int p1 = 0;
        int p2 = 0;
        int p3 = 0;

        while (p1 < s.length()) {

            if (p3 == words[p2].length()) {
                p2++;
                p3 = 0;
            } else if (s.charAt(p1) == words[p2].charAt(p3)) {
                p1++;
                p3++;

            } else {
                return false;
            }

        }

        return true;

    }
}
```


so I modifed the confditon a bit to fit the failed test case and it is perfect

```
class Solution {
    public boolean isPrefixString(String s, String[] words) {

        int p1 = 0;
        int p2 = 0;
        int p3 = 0;

        while (p1 < s.length() && p2 < words.length) {

            if (p3 == words[p2].length()) {
                p2++;
                p3 = 0;
            } else if (s.charAt(p1) == words[p2].charAt(p3)) {
                p1++;
                p3++;

            } else {
                return false;
            }

        }
        
        // u may mess up the conditions and the order but the safety is not guranteed.
        // here I am checking if entire string s is consumed + if i have crossed the last word,
        // but if not crossed the last word yet, did i consume the current word compltelty
        
        return p1 == s.length() && (p2 == words.length || p3 == words[p2].length());
        

    }
}
```


```
class Solution {
    public boolean isPrefixString(String s, String[] words) {

        int p1 = 0;
        int p2 = 0;

        while (p1 < s.length() && p2 < words.length) {

            for (int i = 0; i < words[p2].length(); i++) {

                if (p1 >= s.length() || s.charAt(p1) != words[p2].charAt(i)) {
                    return false;
                }

                p1++;
            } // if for iterates without any return false emasn the word is consumed completely

            p2++; // that's why increased p2

        }

        return p1 == s.length();

    }
}
```

some points for the 2 ptr appraoch-- 

inside the if of for loop  the check p1 >= s.length() is safer boundary check  however since the outer while loop
ensures that p1 runs till the last index and every time we increase p1 by 1. so there cant be any case where p1 > s.length.. at max
it can be equal to the s.length()

s = "ccccccccc";
words = ["c", "cc"];  see this case... where string is bigger and the words are less.  in this case u will face index out of bound for
words.. so to be safe u should check are u withing the bound of words.length p2 < words.length.  

finally while returning u should check if u have covered the entore string s or not... if ur pointerp1 has a value more than
the max index of s i.e equal to string s length  then u should return true
