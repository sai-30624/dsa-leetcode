<h2><a href="https://leetcode.com/problems/remove-duplicates-from-sorted-array">26. Remove Duplicates from Sorted Array</a></h2> <img src='https://img.shields.io/badge/Difficulty-Easy-brightgreen' alt='Difficulty: Easy' /><hr>

**Approach:** Two pointers. Since the array is sorted, duplicates sit next to each other. `k` marks where the next unique value goes; scan with `i` and copy `nums[i]` to `nums[k]` whenever it differs from the last kept value.

- Time: O(n)
- Space: O(1) (in place)
