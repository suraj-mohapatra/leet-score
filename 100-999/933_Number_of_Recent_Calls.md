```java
class RecentCounter {

    private Queue<Integer> queue = new ArrayDeque<>();

    public RecentCounter() {

    }

    public int ping(int t) {
        queue.offer(t);

        int lowerBound = t - 3000;

        while (!queue.isEmpty() && queue.peek() < lowerBound) {
            queue.poll();
        }

        return queue.size();
    }
}
```