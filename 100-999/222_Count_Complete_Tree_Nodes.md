This is my 1st original solution that uses resursion at the end for height imbalance case

```
class Solution {
    public int countNodes(TreeNode root) {

        if (root == null)
            return 0;

        TreeNode curr = root;
        int leftHeight = 0;

        while (curr.left != null) {
            curr = curr.left;
            leftHeight++;
        }

        int expectedCount = (1 << (leftHeight + 1)) - 1; // bit manipulation technique

        curr = root;
        int rightHeight = 0;

        while (curr.right != null) {
            curr = curr.right;
            rightHeight++;
        }

        if (leftHeight == rightHeight) {
            return expectedCount;
        } else {
            return 1 + countNodes(root.left) + countNodes(root.right);
        }

    }
}
```

based on this table I have not even reached the best solutpion.. need tp figureout

| Approach            | Time Complexity | Space Complexity |
| ------------------- | --------------- | ---------------- |
| DFS                 | `O(n)`          | `O(log n)`       |
| BFS                 | `O(n)`          | `O(n)`           |
| Optimized Recursive | `O(log² n)`     | `O(log n)`       |
| Binary Search       | `O(log n)`      | `O(1)`           |

