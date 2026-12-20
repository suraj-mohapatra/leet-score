```
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {
        TreeNode curr = root;

        while (val != curr.val) {
            if (val < curr.val && curr.left != null) {
                curr = curr.left;
            } else if (val > curr.val && curr.right != null) {
                curr = curr.right;
            } else if (val < curr.val && curr.left == null) {
                curr.left = new TreeNode(val);
                return null;
            } else if (val > curr.val && curr.right == null) {
                curr.right = new TreeNode(val);
                return null;
            }

        }

        return curr;

    }
}
```