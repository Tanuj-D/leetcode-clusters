# 01 · Arrays and hashing

## Triggers (read these first)

- "Have I seen this value before?" (duplicate, seen before, appears twice) → **hash set of seen values**
- "Same letters/items in the same amounts?" (anagram, permutation, rearrange) → **dict that counts**: +1 for one input, -1 for the other
- "Find two items that add up to a target" (pair sum, complement) → **dict of value → index**: look up `target - x` before storing `x`
- "Group items that are the same in some way" (group anagrams, equivalent) → **canonical key + dict of key → list** (key = sorted letters)
- "Most frequent / top k" (frequency, top k, most common) → **dict that counts, then sort the keys by count** (biggest first, take `[:k]`)

---

## 217. Contains Duplicate · Easy

[Problem](https://leetcode.com/problems/contains-duplicate/) · Solved 2026-12-14 · Hint level 3

**Pattern:** hash set of seen values
**Trigger:** "Have I seen this value before?" → put values in a set as I go and check membership in O(1).

### Brute force: compare every pair, O(n²) time, O(1) space

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):  # only positions after i: no self-match, each pair once
                if nums[i] == nums[j]:
                    return True
        return False
```

### Hash set: one pass, O(n) time, O(n) space

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        seen = set()
        for i in range(len(nums)):
            if nums[i] in seen:
                return True
            seen.add(nums[i])
        return False
```

**What I learned:** check first, then add. The set only ever holds numbers from earlier positions. Trading O(n) memory for O(n) time instead of O(n²) is the core move of this cluster.

---

## 242. Valid Anagram · Easy

[Problem](https://leetcode.com/problems/valid-anagram/) · Solved 2026-12-14 · Hint level 3

**Pattern:** dict of counts. A set only remembers *whether* I've seen something; a dict remembers *how many times*.
**Trigger:** "Same letters in the same amounts?" → count with a dict: +1 for each letter of `s`, -1 for each letter of `t`. A count below 0 means `t` has more of that letter.

### Counting dict: O(n) time, O(1) space (at most 26 letters)

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        counts = {}
        for letter in s:
            counts[letter] = counts.get(letter, 0) + 1

        for letter in t:
            counts[letter] = counts.get(letter, 0) - 1
            if counts[letter] < 0:
                return False

        return True
```

**What I learned:** my first try used a set, which failed on `"aab"` vs `"abb"` because a set forgets counts. Check the lengths first; then, with equal lengths, any mismatch shows up as some count going negative.

---

## 1. Two Sum · Easy

[Problem](https://leetcode.com/problems/two-sum/) · Solved 2026-12-15 · Hint level 3

**Pattern:** dict of value → index. In 242 the dict stored counts; here it stores *where* I saw each value, because the answer is positions.
**Trigger:** "Find two items that add up to a target" → for each number, the partner I need is `target - number`. Look it up in the dict before storing the current number.

### One-pass dict: O(n) time, O(n) space

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}
        for i in range(len(nums)):
            need = target - nums[i]
            if need in seen:
                return [seen[need], i]
            seen[nums[i]] = i
```

**What I learned:** my first try only checked neighbors (`i` and `i+1`). The pair can be anywhere. Checking before storing means a number never pairs with itself, and when I reach the second half of a pair, the first half is already in the dict. Brute force (two loops, like 217) would be O(n²).

---

## 49. Group Anagrams · Medium

[Problem](https://leetcode.com/problems/group-anagrams/) · Solved 2026-12-16 · Hint level 3 · first Medium

**Pattern:** dict of canonical key → list. Anagrams become identical once their letters are sorted, so the sorted string is a shared label.
**Trigger:** "Group items that are the same in some way" → turn each item into a canonical form and collect items under it in a dict.

### Sorted-key dict: O(n · k log k) time, O(n · k) space

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = {}
        for word in strs:
            label = "".join(sorted(word))     # "tea" -> "aet"
            if label not in groups:
                groups[label] = []
            groups[label].append(word)
        return list(groups.values())
```

**What I learned:** `sorted()` on a string returns a list, and lists can't be dict keys, so join it back into a string. `n` words times `k log k` to sort each one. I had the idea (sorted words as keys) before coding; the Python details were the sticking point.

---

## 347. Top K Frequent Elements · Medium

[Problem](https://leetcode.com/problems/top-k-frequent-elements/) · Solved 2026-12-17 · Hint level 1

**Pattern:** dict that counts, then sort keys by their count.
**Trigger:** "Most frequent / top k" → count each item in a dict, sort the keys by count (biggest first), return the first k.

### Count + sort: O(n log n) time, O(n) space

```python
class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = {}
        for num in nums:
            count[num] = count.get(num, 0) + 1

        my_list = sorted(count, key=lambda num: count[num], reverse=True)
        return my_list[:k]
```

**What I learned:** `sorted()` on a dict sorts its keys, and `key=` decides what to sort by (here, each key's count). It returns a new list, so save or return it. `reverse=True` puts the biggest first, and `[:k]` keeps the first k. Counting is O(n); the sort is the slow part. Follow-up to try on review: beat O(n log n) by using counts as list positions (bucket sort), since no count can be bigger than n.
