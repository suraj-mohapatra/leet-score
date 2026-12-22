My 1st solution is hacky and works well with given constraints of this question.

```
class Solution {
    public int peakIndexInMountainArray(int[] arr) {

        int start = 0;
        int end = arr.length - 1;

        while(true){
            // int mid = (start + end) / 2; // never ever do this
            int mid = start + (end - start) / 2;

            int curr = arr[mid];
            int prev = arr[mid-1]; // boundary check not needed as minimum length is 3
            int next = arr[mid+1]; // boundary check not needed as minimum length is 3

            if(curr > prev && curr > next){
                return mid;
            } else if(curr > prev && curr < next){
                start = mid;
            } else if(curr < prev && curr > next ){
                end = mid;
            }

        }

    }
}
```


this is clean and the best solution which works with any array. boundary checks are reduced and operations  
became safer.
```
class Solution {
    public int peakIndexInMountainArray(int[] arr) {

        int start = 0;
        int end = arr.length - 1;

        while (start < end) {
            int mid = start + (end - start) / 2;

            if (arr[mid] < arr[mid + 1]) {
                start = mid + 1;
            } else {
                end = mid;
            }

        }

        return start;

    }
}
```