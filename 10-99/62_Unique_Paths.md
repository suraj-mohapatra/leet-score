I will 1st do the math appraoch.. m*n, there are m rows and n columns

start =  (0,0) to reach (m-1,n-1) 

so i must move m-1 moves downward + n-1 moves right to reach

total number of moves  = m-1 + n-1  = m+n-2

for a 3 × 3 grid.

- 2 Down moves (D)
- 2 Right moves (R)

task is essentially to arrange:

```
D, D, R, R
```

How many distinct arrangements are possible?

Some examples:

```
DDRR
DRDR
DRRD
RDDR
RDRD
RRDD
```

There are 6 arrangements.

Instead of arranging all movements individually, simply choose the positions of the Down movements.

There are 4 total positions, and you need to select 2 for Down.

Using the combination formula:

```
C(n, r) = n! / (r! * (n-r)!)
```

Substituting:

```
C(4, 2) = 4! / (2! * 2!)
        = 24 / 4
        = 6
```



For an `m × n` grid:

```
Unique Paths = C(m + n - 2, m - 1)
```

Or equivalently:

```
Unique Paths = (m + n - 2)! / ((m - 1)! * (n - 1)!)
```

so in C(N,K) -- it is N!/ (N-K)! * K*

--> (N-K+1)*(N-K+2)...N / K!

```
class Solution {
    public int uniquePaths(int m, int n) {

        int total = m + n - 2;
        int small = Math.min(m-1, n-1);

        long result = 1;

        for (int i = 1; i <= small; i++) {

            result = result * (total - small + i) / i;

        }

        return (int)result;

    }
}
```

carefully observe the constraints and the test cases condition that says,

the test cases are generated so that the answer will be less than or equal to 2 * 10⁹.  
  
and long fits this case, while int result = 1 whould give overflow error... it's just that the test cases are designed to fit long range.


the dp slution is as below .
  
```
class Solution {
    public int uniquePaths(int m, int n) {

        int dp[][] = new int[m][n];

        for (int i = 0; i < n; i++) {
            dp[0][i] = 1;
        }

        for (int i = 0; i < m; i++) {
            dp[i][0] = 1;
        }

        for (int i = 1; i < m; i++) {

            for (int j = 1; j < n; j++) {

                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];

            }

        }

        return dp[m - 1][n - 1];

    }

}
```


time and space 
- Time Complexity: O(m × n) —  visited every cell once.
- Space Complexity: O(m × n) — allocated a 2D DP array.

