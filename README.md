# Contains Duplicate

## Problem
Given an integer array `nums`, return `true` if any value appears at least twice in the array, otherwise return `false`.

---

## Approach
- Use a set to store visited elements
- Traverse the array once
- For each element:
  - If already in set → duplicate found → return True
  - Else → add it to set
- If no duplicates found → return False

---

## Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

---

## Key Insight
Set allows fast lookup (O(1)), so we can detect duplicates efficiently without nested loops.

---

## Example
Input: nums = [1,2,3,1]  
Output: True  

Input: nums = [1,2,3,4]  
Output: False  

---

## Code
```python
def containsDuplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False
