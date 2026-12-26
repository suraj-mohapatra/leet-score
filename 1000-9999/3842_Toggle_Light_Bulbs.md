Worst performing solution 12ms in leetcode
```
class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {

        HashSet<Integer> set = new HashSet<>();

        for (Integer bulb : bulbs) {

            if (set.contains(bulb)) {
                set.remove(bulb);
            } else {
                set.add(bulb);
            }

        }

        return set.stream()
                .sorted()
                .collect(Collectors.toList());

    }
}
```

Better with 10 ms
```
class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {

        HashSet<Integer> set = new HashSet<>();

        for (Integer bulb : bulbs) {

            if (set.contains(bulb)) {
                set.remove(bulb);
            } else {
                set.add(bulb);
            }

        }

        List<Integer> list = set.stream().collect(Collectors.toList());
        Collections.sort(list);

        return list;

    }
}
```

Best solution 3ms
```
class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {

        boolean[] isOn = new boolean[101]; // all bulbs initially off

        for (int bulb : bulbs) {
            isOn[bulb] = !isOn[bulb];
        }

        List<Integer> list = new ArrayList<>();

        for (int i = 1; i <= 100; i++)
            if (isOn[i]) list.add(i);
        
        return list;
    }
}
```