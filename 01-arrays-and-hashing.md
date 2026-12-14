# 01 · Arrays and hashing

## Triggers (read these first)

- "Have I seen this value before?" (duplicate, seen before, appears twice) → **hash set of seen values**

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
