explain - it is like leetcode 739


```
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {

        ArrayDeque<Integer> stack = new ArrayDeque<>();

        Map<Integer, Integer> map = new HashMap<>();

        int[] result = new int[nums1.length];

        for (int i = 0; i < nums2.length; i++) {

            while (!stack.isEmpty() && nums2[i] > stack.peek()) {
                map.put(stack.peek(), nums2[i]);
                stack.pop();
            }

            stack.push(nums2[i]);

        }

        for (int i = 0; i < nums1.length; i++) {
            if (map.get(nums1[i]) != null) {
                result[i] = map.get(nums1[i]);
            } else {
                result[i] = -1;
            }
        }

        return result;

    }
}
```