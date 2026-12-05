challenge -- I misunderstood the problem.. I thought the input string is to be treated as circular string  i.e if   string is   "ahz" or "ahb" then the 1st and end charcater to be compared if they are 1 charcater apart or a-z special case. But I was wrong. removal of adjacent characters(pair) must be done L2R.

I did this solution earlier beacse leetcode hints says -- to use stack...  But later got explored that StringBuffer is better appraoch so I discarded this.
```
public String resultingString(String s) {

    Deque<Character> stack = new ArrayDeque<>();

    for (int i = 0; i < s.length(); i++) {

        char current = s.charAt(i);

        if (stack.isEmpty()) {
            stack.push(current);
        } else {
            char top = stack.peek();

            if (Math.abs(current - top) == 1 || 
                (current == 'a' && top == 'z') ||
                (current == 'z' && top == 'a')) {
                stack.pop();
            } else {
                stack.push(current);
            }
        }
    }

    StringBuilder result = new StringBuilder();

    while (!stack.isEmpty()) {
        result.append(stack.removeLast());
    }

    return result.toString();
}
```


better solution.. here I am iterating over the string characters and if the buffer is empoty I push the character and in the next iteration i ned to check if the current character is one character apart or behind the last entered character in the buffer. but thats not enough as the secial case a-z need to be taken care.. so I tookt the mod of the ascii difference..  
as we know a---97  and z is 122  so diff is z-a = 25....  so in my loop if the diff is 1 or 25  then 1%25 ==1  and 25%25 ==0  
the if consition look cluttered here.  so I can use a boolean variable outside the if but one thing to make sure the diff should b computed only if sb length is > 0
```
class Solution {

    public String resultingString(String s) {

        StringBuilder sb = new StringBuilder();

        for (char c : s.toCharArray()) {

            if (sb.length() > 0 && (Math.abs(sb.charAt(sb.length() - 1) - c) == 1
                    || Math.abs(sb.charAt(sb.length() - 1) - c) == 25)) {
                        
                sb.deleteCharAt(sb.length() - 1);
            } else {
                sb.append(c);
            }
        }

        return sb.toString();
    }
}
```






