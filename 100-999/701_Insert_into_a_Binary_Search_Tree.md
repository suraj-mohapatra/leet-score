```
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {

        TreeNode curr = root;

        if (root == null)
            return new TreeNode(val);

        while (curr != null) {
            if (val < curr.val && curr.left != null) {
                curr = curr.left;
            } else if (val > curr.val && curr.right != null) {
                curr = curr.right;
            } else if (val < curr.val && curr.left == null) {
                curr.left = new TreeNode(val);
                break;
            } else if (val > curr.val && curr.right == null) {
                curr.right = new TreeNode(val);
                break;
            }
        }

        return root;

    }
}
```