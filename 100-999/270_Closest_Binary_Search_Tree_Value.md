https://takeuforward.org/practice/dsa/closest-binary-search-tree-value?sidebar=0

```
class Solution {
    public int closestValue(TreeNode root, double target) {
        TreeNode curr = root;

        double diff = Math.abs(root.val - target);
        double bestDiff = diff;
        TreeNode closest = root;

        while(curr !=null){

            if(target == curr.val){
                closest = curr;
                return closest.val;
            } else if (target < curr.val) {
                diff = Math.abs(curr.val - target);
                if(diff < bestDiff){
                    closest = curr;
                    bestDiff = Math.min(diff, bestDiff);
                }                
                curr = curr.left;
            } else if (target > curr.val) {                
                diff = Math.abs(curr.val - target);
                if(diff < bestDiff){
                    closest = curr;
                    bestDiff = Math.min(diff, bestDiff);
                }
                curr = curr.right;
            }

        }

        return closest.val;
    }
}
```