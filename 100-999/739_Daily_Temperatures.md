explanation -  
Input: temperatures = [73,74,75,71,69,72,76,73]   
Output: [1,1,4,2,1,1,0,0]

aim is to find the next warmer day for each day in the array. in the noirmal brute force appraoch, for each day in the termpaerature array I would check if any further day is warmer. at the 1st encounter of any warmer day the difference cna be calculated and stored in the result array. But this way the time complexity becomes O(N²).

So I used a monotonic stack especially a monotonic decreasing stack (non-increasing order).  
it is quite eveident from the question that I need a loop to loop through each day in the termperature array to find the next warmer day.  
so while looping through if i see that the current day temperature is higher than the previous day then I dont have to remember the the past day  
that it has not yet gotten a warmer day. basiclly i dont want to keep track of such previous days.  
only cases when the current day's temperature is <= previous one then we need to keep a track of the older one until it gets a warmer day.  
  
With loop's 1st iteration our current tempaerture dont have any previous temoerature to compare to, so we inserted that to the stack. in the 2nd iteration say the current temp is either less or same as that of the previous day then also we have not gotten a warmer. So we will push it to t he stack again. in the thord iteration assume we got a warmer day then both of the rpevious days got their next warmer days , so they are done, we can pop the 2 previous days push the 3rd day temperature. similary in 4th iteration same logic applies.  
  
So, at any given time we are pushing the element exactly once and we are popping previous element(s) at most once, means an elemt may pop or may not but push must happen for all the elements.  so for each outer loop iteration we can't formulate how many times the inner while will iterate. inner while input-dependent or data-dependent. for any random input size N we cant not say that the inner while loop runs x amount of time for each outer itearion. But for a given input the execution time is deterministic. Also as we know that for each element the pop happens at most one time, hence for all the elemtns total pops across all the outer iterations must not exceed N times.  
  
so toal push + total max possible pops = N+N = 2N which is O(N) amortized. It is amortized because the cost of one iteration can vary significantly, but the total cost across all iterations has a guaranteed upper bound.

```
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {

        ArrayDeque<Integer> stack = new ArrayDeque<>();
        
        int[] result = new int[temperatures.length];

        for (int i = 0; i < temperatures.length; i++) {

            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {

                int prevIndex = stack.pop();

                result[prevIndex] = i - prevIndex;
            }

            stack.push(i);
        }

        return result;
    }
}
```