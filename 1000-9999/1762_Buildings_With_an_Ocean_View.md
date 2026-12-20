This problem is locked and avaialable for premium user. It is availabe in the internet. I could not bypass the leetcode paywall by using https://www.removepaywall.com/  

```
Problem Description
You have n buildings arranged in a line from left to right. Each building has a specific height given in an array heights of size n.

The ocean is located to the right of all buildings. A building has an "ocean view" if it can see the ocean without any obstructions. This means a building can see the ocean only if all the buildings to its right are shorter than it is.

Your task is to find all buildings that have an ocean view and return their indices (0-indexed) in increasing order.

For example, if heights = [4, 2, 3, 1]:

Building at index 0 (height 4) can see the ocean because all buildings to its right (2, 3, 1) are shorter
Building at index 1 (height 2) cannot see the ocean because building at index 2 (height 3) is taller
Building at index 2 (height 3) can see the ocean because the only building to its right (1) is shorter
Building at index 3 (height 1) can always see the ocean as it's the rightmost building
The answer would be [0, 2, 3].
```

```
class Solution {
    public int[] findBuildings(int[] heights) {

        ArrayList<Integer> buildings_with_ocean_view = new ArrayList<>(); //Space: O(N)

        int max_height_seen = 0;

        for (int i = heights.length - 1; i >= 0; i--) { //Time: O(N)

            if (heights[i] > max_height_seen) {
                buildings_with_ocean_view.add(i);
                max_height_seen = heights[i];
            }
        }

        Collections.sort(buildings_with_ocean_view); // TimSort

        return buildings_with_ocean_view.stream()
                .mapToInt(Integer::intValue)
                .toArray();                         // Time: O(N) for the stream
    }
}
```

```
TimSort characteristics:
Case	Time complexity
Best	O(N)
Average	O(N log N)
Worst	O(N log N)

Auxiliary space: O(N) in the worst case.
```


NetApp asked this question with a diff variant.. in place of ocean there was a land mark and landmark was to the left of the building at index 0.
also asked if you can demolish one building to maxmimizer the number of buildings

this probelm is available on neetcode as well.. it says to use Array, Stack, Monotonic stack.
however using Greedy + Two-Pass Array Traversal + Running Maximum we can solve it as well.. need to do




follow up - https://leetcode.com/discuss/post/6282370/1762-buildings-with-an-ocean-view-all-fo-26kp/  
  
or, 







