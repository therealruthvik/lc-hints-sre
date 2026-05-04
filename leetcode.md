# LeetCode Hints & Workarounds — 10 Week Google SRE Plan

**How to use:** Stuck on problem? Read hint. Try again 30 min. If still stuck, read approach + workaround. Implement. Push to GitHub.

Track pattern, not just problem count.

---

## Week 1 — Arrays, Hashing, Two-Pointer Foundation

### 49. Group Anagrams [Medium]
**Pattern:** Hashing  
**Hint:** Words with same letters (anagrams) should land in same group. How encode?  
**Approach:** Sort letters in each word → sorted key = group ID. Use hashmap(key → list).  
**Workaround if stuck:** Don't sort whole word. Sort just the chars. `''.join(sorted(word))` → group key.  
**Time/Space:** O(n*k*log(k)) / O(n*k) where k = max word length.  
**Why it works for SRE:** Grouping by fingerprint (sorted chars = fingerprint). Maps to "cluster similar metrics."

---

### 238. Product of Array Except Self [Medium]
**Pattern:** Prefix products  
**Hint:** Don't divide. Can't use division anyway (zero case). Build left product, right product.  
**Approach:** 
- Pass 1: left[i] = product of all elements to LEFT of i.
- Pass 2: right[i] = product of all elements to RIGHT of i.
- Result: left[i] * right[i].
**Workaround if stuck:** Trace example: `[1,2,3,4]` → left = `[1, 1, 2, 6]`, right = `[24, 12, 4, 1]`, result = `[24, 12, 8, 6]`.  
**Time/Space:** O(n) / O(1) (output not counting).  
**Why SRE:** Compute aggregates in single pass. Same pattern: request rate (left) × remaining capacity (right) = safe requests.

---

### 128. Longest Consecutive Sequence [Medium]
**Pattern:** Hashing  
**Hint:** Sort = O(n log n). Can you do better? Use set.  
**Approach:**
- Convert to set O(1) lookup.
- Iterate nums. If `num-1` NOT in set, start a sequence.
- Count consecutive until `num+1` not found.
**Workaround if stuck:** Don't check every number. Only start streak from "sequence start" (where num-1 missing).  
**Time/Space:** O(n) / O(n).  
**Why SRE:** Finding longest uptime window. Same sequence logic.

---

### 11. Container With Most Water [Medium]
**Pattern:** Two-pointer  
**Hint:** Two pointers start at edges. Which to move inward?  
**Approach:**
- Left pointer = 0, right = n-1.
- Area = min(height[L], height[R]) × (R - L).
- Move the SHORTER line inward (only hope to get bigger).
- Track max.
**Workaround if stuck:** Code:
```python
l, r = 0, len(h) - 1
max_area = 0
while l < r:
    area = min(h[l], h[r]) * (r - l)
    max_area = max(max_area, area)
    if h[l] < h[r]:
        l += 1
    else:
        r -= 1
return max_area
```
**Time/Space:** O(n) / O(1).

---

### 15. 3Sum [Medium]
**Pattern:** Two-pointer + sorting  
**Hint:** Sort first. For each element, use two-pointer to find pair that sums to `-target`.  
**Approach:**
1. Sort array.
2. Outer loop: fix first num, skip duplicates.
3. Inner: two-pointer on rest. If sum < target, move left++. If sum > target, move right--. If equal, record.
**Workaround if stuck:** 
```python
nums.sort()
result = []
for i in range(len(nums) - 2):
    if i > 0 and nums[i] == nums[i-1]: continue  # Skip dup
    target = -nums[i]
    l, r = i + 1, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            result.append([nums[i], nums[l], nums[r]])
            while l < r and nums[l] == nums[l+1]: l += 1
            while l < r and nums[r] == nums[r-1]: r -= 1
            l += 1; r -= 1
        elif s < target: l += 1
        else: r -= 1
return result
```
**Time/Space:** O(n²) / O(1).

---

### 42. Trapping Rain Water [Hard] ⭐
**Pattern:** Two-pointer / stack  
**Hint:** Water trapped at i = min(max_left, max_right) - height[i].  
**Approach (Two-pointer):**
- Left = 0, right = n-1. Track max_left, max_right.
- Move the side with smaller max (water trapped on that side).
- Update max as you go.
**Workaround if stuck:**
```python
if not nums: return 0
l, r = 0, len(nums) - 1
max_l = max_r = 0
trapped = 0
while l < r:
    if nums[l] < nums[r]:
        if nums[l] >= max_l:
            max_l = nums[l]
        else:
            trapped += max_l - nums[l]
        l += 1
    else:
        if nums[r] >= max_r:
            max_r = nums[r]
        else:
            trapped += max_r - nums[r]
        r -= 1
return trapped
```
**Time/Space:** O(n) / O(1).  
**Why SRE:** Capacity left = min(max capacity up to here, max capacity after). Same math as load balancing.

---

### BONUS: 1. Two Sum [Easy → Upgrade to constrained versions]
**Pattern:** Hashing  
**Hint:** Use hashmap to find complement in one pass.  
**Approach:** For each num, check if (target - num) in map. If yes, found. If no, add num to map.  
**Time/Space:** O(n) / O(n).  
**Bonus hard:** 170. Two Sum III - Data Structure Design [Medium] — implement add() and find() methods.

---

### BONUS: 16. 3Sum Closest [Medium]
**Pattern:** Two-pointer (same as 15)  
**Hint:** Sort. For each i, two-pointer. Track closest sum seen so far.  
**Workaround:** Same as 15 but instead of exact match, track `closest_sum` and update if `|sum - target| < |closest_sum - target|`.

---

## Week 2 — Sliding Window

### 3. Longest Substring Without Repeating Characters [Medium]
**Pattern:** Sliding window  
**Hint:** Expand right. When duplicate, shrink left.  
**Approach:**
- Use set or hashmap(char → last seen index).
- Right pointer expands. If char in window, move left pointer past last occurrence.
- Track max length.
**Workaround if stuck:**
```python
char_idx = {}
max_len = 0
left = 0
for right in range(len(s)):
    if s[right] in char_idx and char_idx[s[right]] >= left:
        left = char_idx[s[right]] + 1
    char_idx[s[right]] = right
    max_len = max(max_len, right - left + 1)
return max_len
```
**Time/Space:** O(n) / O(min(n, charset)).

---

### 424. Longest Repeating Character Replacement [Medium]
**Pattern:** Sliding window + frequency map  
**Hint:** Window valid if (window_size - max_freq_in_window) ≤ k (k replacements allowed).  
**Approach:**
- Sliding window [left, right]. Track char frequency in window.
- Expand right. If invalid (too many distinct chars to fix with k replacements), shrink left.
**Workaround if stuck:**
```python
char_count = {}
max_freq = 0
left = 0
for right in range(len(s)):
    char_count[s[right]] = char_count.get(s[right], 0) + 1
    max_freq = max(max_freq, char_count[s[right]])
    
    # Invalid: need more than k replacements
    if (right - left + 1) - max_freq > k:
        char_count[s[left]] -= 1
        left += 1
result = right - left + 1
```
**Time/Space:** O(n) / O(26).

---

### 567. Permutation in String [Medium]
**Pattern:** Sliding window + character frequency  
**Hint:** s1 permutation in s2? Match char frequencies in window size = len(s1).  
**Approach:**
- Create freq map of s1.
- Sliding window on s2, size = len(s1).
- Check if freqs match at each step.
**Workaround if stuck:**
```python
if len(s1) > len(s2): return False
s1_count = Counter(s1)
window_count = Counter(s2[:len(s1)])
if window_count == s1_count: return True

for i in range(len(s1), len(s2)):
    # Add new char to right
    window_count[s2[i]] += 1
    # Remove leftmost char
    window_count[s2[i - len(s1)]] -= 1
    if window_count[s2[i - len(s1)]] == 0:
        del window_count[s2[i - len(s1)]]
    if window_count == s1_count: return True
return False
```
**Time/Space:** O(n) / O(26).

---

### 1493. Longest Subarray of 1s After Deleting One Element [Medium]
**Pattern:** Sliding window  
**Hint:** Find longest subarray with AT MOST one 0. Delete that 0 mentally.  
**Approach:**
- Expand right. Count zeros in window.
- If zeros > 1, shrink left.
- Answer = max window size - 1 (the deleted 0).
**Workaround if stuck:**
```python
left = 0
zeros = 0
max_len = 0
for right in range(len(nums)):
    if nums[right] == 0:
        zeros += 1
    while zeros > 1:
        if nums[left] == 0:
            zeros -= 1
        left += 1
    max_len = max(max_len, right - left)  # -1 for the zero we delete
return max_len
```
**Time/Space:** O(n) / O(1).

---

### 1004. Max Consecutive Ones III [Medium]
**Pattern:** Sliding window  
**Hint:** Replace up to k zeros with ones. Find longest window with ≤ k zeros.  
**Approach:** Same as 424 or 1493. Expand window, track zeros. If zeros > k, shrink.  
**Time/Space:** O(n) / O(1).

---

### 76. Minimum Window Substring [Hard] ⭐
**Pattern:** Sliding window + hashmap  
**Hint:** Expand right until window contains all chars of t. Then shrink left.  
**Approach:**
1. Build freq map of t.
2. Expand right. Track how many UNIQUE chars of t are "satisfied" (count ≥ t_freq).
3. When all satisfied, shrink left to find smallest valid window.
4. Track smallest window seen.
**Workaround if stuck:**
```python
if len(s) < len(t): return ""
t_count = Counter(t)
window_count = {}
formed = 0  # unique chars in window with freq ≥ t's freq
required = len(t_count)
left = 0
min_len = float('inf')
min_left = 0

for right in range(len(s)):
    window_count[s[right]] = window_count.get(s[right], 0) + 1
    if s[right] in t_count and window_count[s[right]] == t_count[s[right]]:
        formed += 1
    
    while formed == required and left <= right:
        if right - left + 1 < min_len:
            min_len = right - left + 1
            min_left = left
        window_count[s[left]] -= 1
        if s[left] in t_count and window_count[s[left]] < t_count[s[left]]:
            formed -= 1
        left += 1

return s[min_left:min_left + min_len] if min_len != float('inf') else ""
```
**Time/Space:** O(n + m) / O(n + m).  
**Why SRE:** Find minimum log window containing all error types. Same pattern.

---

### BONUS: 239. Sliding Window Maximum [Hard]
**Pattern:** Sliding window + deque  
**Hint:** Maintain decreasing deque of indices. Front = max in current window.  
**Approach:**
- Deque stores indices in DECREASING order of values.
- For each new element: remove indices outside window, remove smaller indices from back, add new index.
**Time/Space:** O(n) / O(k).

---

## Week 3 — Stack & Monotonic Stack

### 150. Evaluate Reverse Polish Notation [Medium]
**Pattern:** Stack  
**Hint:** Stack = operands. When operator, pop 2, compute, push result.  
**Approach:**
```python
stack = []
ops = {'+', '-', '*', '/'}
for token in tokens:
    if token in ops:
        b = stack.pop()
        a = stack.pop()
        if token == '+': stack.append(a + b)
        elif token == '-': stack.append(a - b)
        elif token == '*': stack.append(a * b)
        elif token == '/': stack.append(int(a / b))  # Truncate towards 0
    else:
        stack.append(int(token))
return stack[0]
```
**Time/Space:** O(n) / O(n).

---

### 22. Generate Parentheses [Medium]
**Pattern:** Backtracking + stack  
**Hint:** Valid: open ≤ n AND close ≤ open at every step.  
**Approach:**
```python
def backtrack(open_cnt, close_cnt, path, n, result):
    if open_cnt == n and close_cnt == n:
        result.append(path)
        return
    if open_cnt < n:
        backtrack(open_cnt + 1, close_cnt, path + '(', n, result)
    if close_cnt < open_cnt:
        backtrack(open_cnt, close_cnt + 1, path + ')', n, result)

result = []
backtrack(0, 0, '', n, result)
return result
```
**Time/Space:** O(Catalan(n)) / O(n).

---

### 739. Daily Temperatures [Medium]
**Pattern:** Monotonic stack  
**Hint:** For each day, find next WARMER day. Use decreasing stack.  
**Approach:**
- Stack stores indices of temps in DECREASING order.
- For each temp: pop all smaller temps from stack, record distance, push current.
**Workaround if stuck:**
```python
result = [0] * len(temperatures)
stack = []  # (temp, index)
for i, t in enumerate(temperatures):
    while stack and stack[-1][0] < t:
        prev_temp, prev_idx = stack.pop()
        result[prev_idx] = i - prev_idx
    stack.append((t, i))
return result
```
**Time/Space:** O(n) / O(n).  
**Why SRE:** Next alert threshold breach. Same pattern.

---

### 853. Car Fleet [Medium]
**Pattern:** Monotonic stack + sorting  
**Hint:** Sort by position. Car catches previous car if time-to-target smaller.  
**Approach:**
1. Create (position, speed) pairs.
2. Sort by position descending.
3. For each car, compute time_to_target = (target - pos) / speed.
4. Use decreasing stack: if time ≤ top of stack, car merges (fleet).
**Workaround if stuck:**
```python
pairs = sorted(zip(position, speed), reverse=True)
stack = []
for pos, speed in pairs:
    time = (target - pos) / speed
    if not stack or time > stack[-1]:
        stack.append(time)
return len(stack)
```
**Time/Space:** O(n log n) / O(n).

---

### 71. Simplify Path [Medium]
**Pattern:** Stack  
**Hint:** Parse by `/`. Skip `.`, `..`. Build path from stack.  
**Approach:**
```python
stack = []
for part in path.split('/'):
    if part == '' or part == '.': continue
    elif part == '..': 
        if stack: stack.pop()
    else:
        stack.append(part)
return '/' + '/'.join(stack)
```
**Time/Space:** O(n) / O(n).

---

### 84. Largest Rectangle in Histogram [Hard] ⭐
**Pattern:** Monotonic stack  
**Hint:** For each bar, find left and right boundaries where bar is tallest.  
**Approach:**
- Maintain increasing stack of (height, index).
- For each bar: pop taller bars, compute their areas (width = current_idx - popped_idx - 1).
**Workaround if stuck:**
```python
stack = []
max_area = 0
for i, h in enumerate(heights):
    start = i
    while stack and stack[-1][0] > h:
        idx, height = stack.pop()
        area = height * (i - idx)
        max_area = max(max_area, area)
        start = idx
    if h > 0:
        stack.append((start, h))
for idx, h in stack:
    area = h * (len(heights) - idx)
    max_area = max(max_area, area)
return max_area
```
**Time/Space:** O(n) / O(n).

---

### BONUS: 20. Valid Parentheses [Easy → Good warm-up]
**Pattern:** Stack  
**Hint:** Push opening brackets. Pop and match closing brackets.  
**Time/Space:** O(n) / O(n).

---

## Week 4 — Binary Search (incl. binary search on answer)

### 33. Search in Rotated Sorted Array [Medium]
**Pattern:** Binary search  
**Hint:** One half is always sorted. Check if target in sorted half.  
**Approach:**
```python
left, right = 0, len(nums) - 1
while left <= right:
    mid = (left + right) // 2
    if nums[mid] == target:
        return mid
    if nums[left] <= nums[mid]:  # Left half sorted
        if nums[left] <= target < nums[mid]:
            right = mid - 1
        else:
            left = mid + 1
    else:  # Right half sorted
        if nums[mid] < target <= nums[right]:
            left = mid + 1
        else:
            right = mid - 1
return -1
```
**Time/Space:** O(log n) / O(1).

---

### 153. Find Minimum in Rotated Sorted Array [Medium]
**Pattern:** Binary search  
**Hint:** Minimum is at rotation point. Compare mid with right to determine which half has min.  
**Approach:**
```python
left, right = 0, len(nums) - 1
while left < right:
    mid = (left + right) // 2
    if nums[mid] > nums[right]:
        left = mid + 1
    else:
        right = mid
return nums[left]
```
**Time/Space:** O(log n) / O(1).

---

### 875. Koko Eating Bananas [Medium] ⭐ SRE
**Pattern:** Binary search on answer  
**Hint:** Guess a speed. Check if Koko can finish within h hours. Minimize speed.  
**Approach:**
1. Binary search on speed: [1, max(piles)].
2. For each speed, compute hours needed: sum(ceil(pile / speed)).
3. Find minimum speed where hours ≤ h.
**Workaround if stuck:**
```python
import math
def can_finish(piles, speed, h):
    return sum(math.ceil(p / speed) for p in piles) <= h

left, right = 1, max(piles)
while left < right:
    mid = (left + right) // 2
    if can_finish(piles, mid, h):
        right = mid
    else:
        left = mid + 1
return left
```
**Time/Space:** O(n log max(piles)) / O(1).  
**Why SRE:** Find minimum throughput (speed) to process all jobs (piles) in time h. Same.

---

### 1011. Capacity to Ship Packages Within D Days [Medium] ⭐ SRE
**Pattern:** Binary search on answer  
**Hint:** Guess capacity. Check if all packages ship in D days. Minimize capacity.  
**Approach:** Same as 875. Binary search on capacity [max(weights), sum(weights)].  
**Workaround if stuck:**
```python
def can_ship(weights, capacity, days):
    curr_load = 0
    ship_count = 1
    for w in weights:
        if curr_load + w > capacity:
            ship_count += 1
            curr_load = 0
        curr_load += w
    return ship_count <= days

left, right = max(weights), sum(weights)
while left < right:
    mid = (left + right) // 2
    if can_ship(weights, mid, days):
        right = mid
    else:
        left = mid + 1
return left
```
**Time/Space:** O(n log sum) / O(1).  
**Why SRE:** Find minimum node capacity (GB/sec) to ship all data in D days.

---

### 981. Time-Based Key-Value Store [Medium]
**Pattern:** Binary search + design  
**Hint:** Store (timestamp, value) for each key. Binary search timestamp on get.  
**Approach:**
```python
class TimeMap:
    def __init__(self):
        self.store = {}  # key → [(timestamp, value), ...]
    
    def set(self, key, value, timestamp):
        if key not in self.store:
            self.store[key] = []
        self.store[key].append((timestamp, value))
    
    def get(self, key, timestamp):
        if key not in self.store:
            return ""
        values = self.store[key]
        left, right = 0, len(values) - 1
        result = ""
        while left <= right:
            mid = (left + right) // 2
            if values[mid][0] <= timestamp:
                result = values[mid][1]
                left = mid + 1
            else:
                right = mid - 1
        return result
```
**Time/Space (set/get):** O(1) / O(n log n) / O(n).

---

### 4. Median of Two Sorted Arrays [Hard] ⭐
**Pattern:** Binary search on array  
**Hint:** Partition both arrays such that left half = right half size (or differ by 1). Median = max(left) or (max(left) + min(right)) / 2.  
**Approach:**
- Binary search on smaller array to find partition.
- For each partition, check if it's valid (max_left ≤ min_right for both).
**Workaround if stuck:** Advanced. Read editorial first, then implement.  
**Time/Space:** O(log(min(m,n))) / O(1).

---

### BONUS: 34. Find First and Last Position of Element in Sorted Array [Medium]
**Pattern:** Binary search (two variants)  
**Hint:** Find leftmost and rightmost positions separately.  
**Time/Space:** O(log n) / O(1).

---

## Week 5 — Heap / Top-K / Streams

### 215. Kth Largest Element in Array [Medium]
**Pattern:** Heap  
**Hint:** Min-heap of size k. Top = kth largest.  
**Approach:**
```python
import heapq
heap = []
for num in nums:
    heapq.heappush(heap, num)
    if len(heap) > k:
        heapq.heappop(heap)
return heap[0]
```
**Time/Space:** O(n log k) / O(k).  
**Alternative:** Quickselect O(n) average, but heap is simpler.

---

### 347. Top K Frequent Elements [Medium] ⭐ SRE
**Pattern:** Heap + frequency map  
**Hint:** Count frequencies. Min-heap of size k on frequency.  
**Approach:**
```python
from collections import Counter
import heapq
count = Counter(nums)
heap = []
for num, freq in count.items():
    heapq.heappush(heap, (freq, num))
    if len(heap) > k:
        heapq.heappop(heap)
return [num for freq, num in heap]
```
**Time/Space:** O(n log k) / O(n).  
**Why SRE:** Top k noisy hosts by error count. Same.

---

### 973. K Closest Points to Origin [Medium]
**Pattern:** Heap  
**Hint:** Min-heap on distance. Pop until k remain.  
**Approach:**
```python
import heapq
heap = [(x*x + y*y, i) for i, (x, y) in enumerate(points)]
heapq.heapify(heap)
# Get k smallest
smallest = heapq.nsmallest(k, heap)
return [points[i] for _, i in smallest]
```
**Time/Space:** O(n log k) / O(k).

---

### 703. Kth Largest Element in Stream [Medium] ⭐ SRE
**Pattern:** Heap (streaming)  
**Hint:** Maintain min-heap of size k. add() pushes, add() pops if > k.  
**Approach:**
```python
class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.heap = nums
        heapq.heapify(self.heap)
        while len(self.heap) > k:
            heapq.heappop(self.heap)
    
    def add(self, val):
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]  # Kth largest (min of heap)
```
**Time (add):** O(log k).  
**Why SRE:** Streaming kth percentile metric. add() = new data point.

---

### 621. Task Scheduler [Medium] ⭐ SRE
**Pattern:** Heap + greedy  
**Hint:** Most frequent task scheduled first (to spread out idle time). Greedy: always pick most frequent available task.  
**Approach:**
```python
from collections import Counter
import heapq
count = Counter(tasks)
heap = [-freq for freq in count.values()]  # Max-heap
heapq.heapify(heap)

time = 0
while heap:
    # Try to fit n+1 tasks (n cooldown + current)
    temp = []
    for _ in range(n + 1):
        if heap:
            temp.append(heapq.heappop(heap))
        time += 1
    for freq in temp:
        if freq + 1 < 0:  # freq is negative
            heapq.heappush(heap, freq + 1)
    # If heap empty, we're done (don't add extra idle time)
    if not heap:
        break

return time
```
**Time/Space:** O(n log n) / O(26).  
**Why SRE:** Schedule repeated alerts (task = alert type, freq = count). Cool down n time units between repeats.

---

### 295. Find Median from Data Stream [Hard] ⭐⭐ SRE
**Pattern:** Two heaps  
**Hint:** Max-heap (left) + min-heap (right). Maintain sizes: |left| = |right| or |left| = |right| + 1.  
**Approach:**
```python
import heapq
class MedianFinder:
    def __init__(self):
        self.small = []  # Max-heap (negate values)
        self.large = []  # Min-heap
    
    def addNum(self, num):
        # Always add to small first (max-heap)
        heapq.heappush(self.small, -num)
        
        # Ensure small.top <= large.top
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        
        # Maintain size: |small| = |large| or |small| = |large| + 1
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)
    
    def findMedian(self):
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0
```
**Time (addNum/median):** O(log n) / O(1).  
**Why SRE:** Live p50/p95 latency. addNum = new latency point. findMedian = current p50. **MUST memorize.**

---

### BONUS: 358. Rearrange String K Distance Apart [Hard]
**Pattern:** Heap + deque  
**Hint:** Most frequent char first. Queue for cooldown.  
**Time/Space:** O(n log n) / O(n).

---

## Week 6 — Graphs (BFS/DFS)

### 200. Number of Islands [Medium]
**Pattern:** DFS/BFS  
**Hint:** Island = connected component. DFS/BFS marks visited.  
**Approach (DFS):**
```python
def dfs(grid, i, j, rows, cols):
    if i < 0 or i >= rows or j < 0 or j >= cols or grid[i][j] == '0':
        return
    grid[i][j] = '0'  # Mark visited
    dfs(grid, i+1, j, rows, cols)
    dfs(grid, i-1, j, rows, cols)
    dfs(grid, i, j+1, rows, cols)
    dfs(grid, i, j-1, rows, cols)

count = 0
rows, cols = len(grid), len(grid[0])
for i in range(rows):
    for j in range(cols):
        if grid[i][j] == '1':
            dfs(grid, i, j, rows, cols)
            count += 1
return count
```
**Time/Space:** O(m*n) / O(m*n).

---

### 133. Clone Graph [Medium]
**Pattern:** DFS + hashmap  
**Hint:** DFS to traverse. Hashmap to track cloned nodes (avoid cycles).  
**Approach:**
```python
def cloneGraph(node):
    if not node: return None
    cloned = {}
    
    def dfs(n):
        if n in cloned:
            return cloned[n]
        cloned[n] = Node(n.val)
        for neighbor in n.neighbors:
            cloned[n].neighbors.append(dfs(neighbor))
        return cloned[n]
    
    return dfs(node)
```
**Time/Space:** O(V + E) / O(V).

---

### 207. Course Schedule [Medium] ⭐ SRE
**Pattern:** Topological sort + cycle detection  
**Hint:** If cycle exists in prerequisite graph → impossible. Use DFS + 3-state coloring.  
**Approach (DFS):**
```python
def canFinish(numCourses, prerequisites):
    # 0 = unvisited, 1 = visiting, 2 = visited
    state = [0] * numCourses
    graph = [[] for _ in range(numCourses)]
    for u, v in prerequisites:
        graph[u].append(v)
    
    def has_cycle(node):
        if state[node] == 1: return True  # Back edge = cycle
        if state[node] == 2: return False
        
        state[node] = 1  # Visiting
        for neighbor in graph[node]:
            if has_cycle(neighbor):
                return True
        state[node] = 2  # Visited
        return False
    
    for i in range(numCourses):
        if state[i] == 0 and has_cycle(i):
            return False
    return True
```
**Time/Space:** O(V + E) / O(V).  
**Why SRE:** Deploy DAG: course = service, prereq = dependency. If cycle → circular dependency → blocked.

---

### 210. Course Schedule II [Medium] ⭐ SRE
**Pattern:** Topological sort  
**Hint:** Same as 207 but return topo order instead of bool.  
**Approach (DFS):**
```python
def findOrder(numCourses, prerequisites):
    state = [0] * numCourses
    order = []
    graph = [[] for _ in range(numCourses)]
    for u, v in prerequisites:
        graph[u].append(v)
    
    def has_cycle(node):
        if state[node] == 1: return True
        if state[node] == 2: return False
        state[node] = 1
        for neighbor in graph[node]:
            if has_cycle(neighbor):
                return True
        state[node] = 2
        order.append(node)  # Post-order = topo order
        return False
    
    for i in range(numCourses):
        if state[i] == 0 and has_cycle(i):
            return []
    return order
```
**Time/Space:** O(V + E) / O(V).

---

### 994. Rotting Oranges [Medium]
**Pattern:** Multi-source BFS  
**Hint:** Start BFS from all rotten oranges simultaneously. Spread in "waves."  
**Approach:**
```python
from collections import deque
queue = deque()
fresh = 0
for i in range(len(grid)):
    for j in range(len(grid[0])):
        if grid[i][j] == 2:
            queue.append((i, j, 0))
        elif grid[i][j] == 1:
            fresh += 1

minutes = 0
directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
while queue:
    i, j, time = queue.popleft()
    minutes = max(minutes, time)
    for di, dj in directions:
        ni, nj = i + di, j + dj
        if 0 <= ni < len(grid) and 0 <= nj < len(grid[0]) and grid[ni][nj] == 1:
            grid[ni][nj] = 2
            fresh -= 1
            queue.append((ni, nj, time + 1))
return minutes if fresh == 0 else -1
```
**Time/Space:** O(m*n) / O(m*n).

---

### 269. Alien Dictionary [Hard]
**Pattern:** Topological sort on characters  
**Hint:** Compare adjacent words to deduce character order. Build graph. Topo sort.  
**Approach:**
1. Build directed graph: if word1[:i] = word2[:i] and word1[i] != word2[i], edge word1[i] → word2[i].
2. Topo sort (DFS or Kahn).
**Workaround if stuck:** This is advanced. Understand 207/210 first.

---

### BONUS: 261. Graph Valid Tree [Medium]
**Pattern:** DFS/Union-Find  
**Hint:** Valid tree = no cycles AND all nodes connected. Check both.  
**Time/Space:** O(V + E) / O(V).

---

## Week 7 — Advanced Graphs (Dijkstra, Union-Find)

### 743. Network Delay Time [Medium] ⭐ SRE
**Pattern:** Dijkstra  
**Hint:** Shortest path from node k to all others. Return max distance.  
**Approach:**
```python
import heapq
from collections import defaultdict
graph = defaultdict(list)
for u, v, w in times:
    graph[u].append((w, v))

dist = {i: float('inf') for i in range(1, n+1)}
dist[k] = 0
pq = [(0, k)]

while pq:
    d, u = heapq.heappop(pq)
    if d > dist[u]: continue
    for w, v in graph[u]:
        if dist[u] + w < dist[v]:
            dist[v] = dist[u] + w
            heapq.heappush(pq, (dist[v], v))

max_dist = max(dist.values())
return max_dist if max_dist != float('inf') else -1
```
**Time/Space:** O((V + E) log V) / O(V).  
**Why SRE:** Node k = signal source. Time[u][v][w] = latency. Find max latency = "when does signal reach all nodes?"

---

### 1631. Path With Minimum Effort [Medium]
**Pattern:** Dijkstra (on edge weights, not node sum)  
**Hint:** Minimize maximum edge weight on path. Dijkstra with edge-as-weight.  
**Approach:** Same Dijkstra, but maximize path with MINIMUM maximum edge.  
**Time/Space:** O((m*n) log (m*n)) / O(m*n).

---

### 547. Number of Provinces [Medium]
**Pattern:** Union-Find / DFS  
**Hint:** Province = connected component of cities. Count components.  
**Approach (Union-Find):**
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px != py:
            self.parent[px] = py

uf = UnionFind(n)
for i in range(n):
    for j in range(i+1, n):
        if isConnected[i][j]:
            uf.union(i, j)
return len(set(uf.find(i) for i in range(n)))
```
**Time/Space:** O(n² α(n)) / O(n).  
**α(n)** = inverse Ackermann ≈ constant.

---

### 684. Redundant Connection [Medium]
**Pattern:** Union-Find  
**Hint:** In tree, adding edge = cycle. Find edge that creates cycle.  
**Approach:**
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # Already same component = cycle
        self.parent[px] = py
        return True

uf = UnionFind(len(edges))
for u, v in edges:
    if not uf.union(u-1, v-1):  # If can't union → cycle edge
        return [u, v]
```
**Time/Space:** O(n α(n)) / O(n).

---

### 787. Cheapest Flights Within K Stops [Medium]
**Pattern:** Modified Dijkstra (with stop limit) / Bellman-Ford  
**Hint:** Shortest path with ≤ k stops. Track (cost, node, stops_used).  
**Approach (Dijkstra variant):**
```python
import heapq
pq = [(0, src, 0)]  # (cost, node, stops)
dist = {src: 0}
best_with_stops = {}  # (node, stops) → cost

while pq:
    cost, u, stops = heapq.heappop(pq)
    if stops > k: continue
    if (u, stops) in best_with_stops: continue
    best_with_stops[(u, stops)] = cost
    
    for v, w in graph[u]:
        new_cost = cost + w
        if (v, stops + 1) not in best_with_stops:
            heapq.heappush(pq, (new_cost, v, stops + 1))

return min([best_with_stops[dst, s] for s in range(k+1) if (dst, s) in best_with_stops], default=-1)
```
**Time/Space:** O(E log (V*K)) / O(V*K).

---

### 1584. Min Cost to Connect All Points [Hard]
**Pattern:** Minimum Spanning Tree (Prim's or Kruskal's)  
**Hint:** Connect all points with minimum total distance. Complete graph.  
**Approach (Prim's):**
```python
import heapq
visited = set()
pq = [(0, 0)]
total = 0

while len(visited) < len(points):
    cost, u = heapq.heappop(pq)
    if u in visited: continue
    visited.add(u)
    total += cost
    
    for v in range(len(points)):
        if v not in visited:
            dist = abs(points[u][0] - points[v][0]) + abs(points[u][1] - points[v][1])
            heapq.heappush(pq, (dist, v))

return total
```
**Time/Space:** O(n² log n) / O(n²).

---

### BONUS: 332. Reconstruct Itinerary [Hard]
**Pattern:** Eulerian path + DFS  
**Hint:** Visit all edges exactly once. Hierholzer's algorithm.  
**Time/Space:** O(E log E) / O(V + E).

---

## Week 8 — Intervals + Greedy

### 56. Merge Intervals [Medium] ⭐ SRE
**Pattern:** Intervals  
**Hint:** Sort by start. Merge overlapping.  
**Approach:**
```python
intervals.sort()
merged = [intervals[0]]
for start, end in intervals[1:]:
    if start <= merged[-1][1]:
        merged[-1][1] = max(merged[-1][1], end)
    else:
        merged.append([start, end])
return merged
```
**Time/Space:** O(n log n) / O(1).  
**Why SRE:** Merge overlapping outage windows. Same.

---

### 57. Insert Interval [Medium]
**Pattern:** Intervals  
**Hint:** Add new interval. Merge if overlaps.  
**Approach:**
```python
result = []
i = 0
new_start, new_end = newInterval

# Add all intervals ending before new interval starts
while i < len(intervals) and intervals[i][1] < new_start:
    result.append(intervals[i])
    i += 1

# Merge overlapping
while i < len(intervals) and intervals[i][0] <= new_end:
    new_start = min(new_start, intervals[i][0])
    new_end = max(new_end, intervals[i][1])
    i += 1
result.append([new_start, new_end])

# Add remaining
while i < len(intervals):
    result.append(intervals[i])
    i += 1

return result
```
**Time/Space:** O(n) / O(1).

---

### 435. Non-overlapping Intervals [Medium]
**Pattern:** Greedy + intervals  
**Hint:** Remove minimum intervals to make no overlap. Greedy: remove longer interval if overlap.  
**Approach:**
```python
intervals.sort(key=lambda x: x[1])  # Sort by end time
removed = 0
prev_end = float('-inf')

for start, end in intervals:
    if start >= prev_end:  # No overlap
        prev_end = end
    else:  # Overlap: remove current (already sorted by end)
        removed += 1

return removed
```
**Time/Space:** O(n log n) / O(1).

---

### 253. Meeting Rooms II [Medium] ⭐ SRE
**Pattern:** Intervals + heap  
**Hint:** Minimum rooms needed = max overlapping meetings. Use min-heap (end times).  
**Approach:**
```python
meetings.sort()
heap = []
for start, end in meetings:
    if heap and heap[0] <= start:
        heapq.heapreplace(heap, end)
    else:
        heapq.heappush(heap, end)
return len(heap)
```
**Time/Space:** O(n log n) / O(n).  
**Why SRE:** On-call schedule. Meeting = on-call slot. Rooms = people needed. Find minimum on-callers.

---

### 763. Partition Labels [Medium]
**Pattern:** Greedy + two-pointer  
**Hint:** Partition string so each char appears in only one partition. Greedy: expand right to include all occurrences.  
**Approach:**
```python
last = {c: i for i, c in enumerate(s)}
result = []
anchor = 0
max_extent = 0
for i, c in enumerate(s):
    max_extent = max(max_extent, last[c])
    if i == max_extent:
        result.append(i - anchor + 1)
        anchor = i + 1
return result
```
**Time/Space:** O(n) / O(1).

---

### 759. Employee Free Time [Hard]
**Pattern:** Intervals + merge  
**Hint:** Merge all busy intervals. Free time = gaps.  
**Approach:**
1. Flatten all busy intervals.
2. Sort + merge.
3. Free = gaps between merged.
**Time/Space:** O(n log n) / O(n).

---

### BONUS: 452. Minimum Number of Arrows to Burst Balloons [Medium]
**Pattern:** Greedy + intervals  
**Hint:** Sort by end. Each arrow pops all balloons at that point.  
**Time/Space:** O(n log n) / O(1).

---

## Week 9 — Design Problems (CRITICAL for SRE)

### 146. LRU Cache [Medium] ⭐⭐ MUST MEMORIZE
**Pattern:** Hashmap + Doubly Linked List  
**Hint:** O(1) get + put. DLL = LRU order. Hashmap = fast lookup.  
**Approach:**
```python
class Node:
    def __init__(self, key, val):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = {}  # key → node
        self.left = Node(0, 0)  # Dummy left (least recent)
        self.right = Node(0, 0)  # Dummy right (most recent)
        self.left.next = self.right
        self.right.prev = self.left
    
    def remove(self, node):
        prev, nxt = node.prev, node.next
        prev.next = nxt
        nxt.prev = prev
    
    def add(self, node):
        prev = self.right.prev
        prev.next = node
        node.prev = prev
        node.next = self.right
        self.right.prev = node
    
    def get(self, key):
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self.remove(node)
        self.add(node)
        return node.val
    
    def put(self, key, val):
        if key in self.cache:
            self.remove(self.cache[key])
        node = Node(key, val)
        self.cache[key] = node
        self.add(node)
        if len(self.cache) > self.cap:
            lru = self.left.next
            self.remove(lru)
            del self.cache[lru.key]
```
**Time (get/put):** O(1) / O(1).  
**Why SRE:** Cache eviction policy. **MEMORIZE FROM SCRATCH BEFORE INTERVIEW.**

---

### 460. LFU Cache [Hard] ⭐⭐
**Pattern:** Hashmap + nested structures  
**Hint:** Track frequency + LRU within each frequency. O(1) operations.  
**Approach:**
```python
from collections import defaultdict
class LFUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.key_to_val = {}
        self.key_to_freq = {}
        self.freq_to_keys = defaultdict(set)  # freq → set of keys
        self.min_freq = 0
    
    def get(self, key):
        if key not in self.key_to_val:
            return -1
        self._update_freq(key)
        return self.key_to_val[key]
    
    def put(self, key, val):
        if self.cap == 0: return
        if key in self.key_to_val:
            self.key_to_val[key] = val
            self._update_freq(key)
            return
        
        if len(self.key_to_val) == self.cap:
            # Evict min freq, oldest in that freq
            evict_key = next(iter(self.freq_to_keys[self.min_freq]))
            self.freq_to_keys[self.min_freq].remove(evict_key)
            del self.key_to_val[evict_key]
            del self.key_to_freq[evict_key]
        
        self.key_to_val[key] = val
        self.key_to_freq[key] = 1
        self.freq_to_keys[1].add(key)
        self.min_freq = 1
    
    def _update_freq(self, key):
        freq = self.key_to_freq[key]
        self.freq_to_keys[freq].remove(key)
        if not self.freq_to_keys[freq]:
            del self.freq_to_keys[freq]
            if freq == self.min_freq:
                self.min_freq += 1
        self.key_to_freq[key] = freq + 1
        self.freq_to_keys[freq + 1].add(key)
```
**Time (get/put):** O(1) / O(1).  
**Why SRE:** Cache eviction by usage frequency. Frequently used data stays.

---

### 380. Insert Delete GetRandom O(1) [Medium]
**Pattern:** Hashmap + array  
**Hint:** Array for values, hashmap for index lookup. Swap-delete to maintain array.  
**Approach:**
```python
class RandomizedSet:
    def __init__(self):
        self.arr = []
        self.idx_map = {}  # val → index
    
    def insert(self, val):
        if val in self.idx_map:
            return False
        self.idx_map[val] = len(self.arr)
        self.arr.append(val)
        return True
    
    def remove(self, val):
        if val not in self.idx_map:
            return False
        idx = self.idx_map[val]
        last = self.arr[-1]
        self.arr[idx] = last
        self.idx_map[last] = idx
        self.arr.pop()
        del self.idx_map[val]
        return True
    
    def getRandom(self):
        return self.arr[random.randint(0, len(self.arr) - 1)]
```
**Time (all):** O(1) / O(1) / O(1).

---

### 1396. Design Underground System [Medium]
**Pattern:** Hashmap design  
**Hint:** Track (start_station, end_station) → [sum_time, count]. Compute average.  
**Approach:**
```python
class UndergroundSystem:
    def __init__(self):
        self.check_ins = {}  # id → (station, time)
        self.routes = {}  # (start, end) → [sum_time, count]
    
    def checkIn(self, id, station_name, t):
        self.check_ins[id] = (station_name, t)
    
    def checkOut(self, id, station_name, t):
        start, start_time = self.check_ins[id]
        travel_time = t - start_time
        route = (start, station_name)
        if route not in self.routes:
            self.routes[route] = [0, 0]
        self.routes[route][0] += travel_time
        self.routes[route][1] += 1
        del self.check_ins[id]
    
    def getAverageTime(self, start_station, end_station):
        sum_time, count = self.routes[(start_station, end_station)]
        return sum_time / count
```
**Time (all):** O(1).

---

### 359. Logger Rate Limiter [Easy*] ⭐
**Pattern:** Hashmap + timestamp  
**Hint:** Track (message → last_timestamp). If new msg timestamp - old ≥ 10, allow.  
**Approach:**
```python
class Logger:
    def __init__(self):
        self.logs = {}  # message → last_timestamp
    
    def shouldPrintMessage(self, timestamp, message):
        if message not in self.logs:
            self.logs[message] = timestamp
            return True
        if timestamp - self.logs[message] >= 10:
            self.logs[message] = timestamp
            return True
        return False
```
**Time/Space:** O(1) / O(n).  
**Why SRE:** Rate limit alert messages. Same pattern.

---

### 362. Design Hit Counter [Medium] ⭐
**Pattern:** Sliding window + deque  
**Hint:** Queue of timestamps. Evict timestamps > 300 sec old.  
**Approach:**
```python
from collections import deque
class HitCounter:
    def __init__(self):
        self.hits = deque()  # timestamps
    
    def recordHit(self, timestamp):
        self.hits.append(timestamp)
    
    def getHits(self, timestamp):
        while self.hits and self.hits[0] <= timestamp - 300:
            self.hits.popleft()
        return len(self.hits)
```
**Time (record):** O(1). **Time (getHits):** O(h) where h = hits in window.  
**Why SRE:** Sliding window of requests. Same.

---

### 642. Design Search Autocomplete System [Hard]
**Pattern:** Trie + heap  
**Hint:** Trie for prefix matching. Heap for top 3 frequent.  
**Approach:** Advanced. Build trie of past searches. On each input, search trie + heap top-3.  
**Time/Space:** O(n log k) / O(n).

---

### BONUS: 900. RLE Iterator [Medium]
**Pattern:** Design  
**Hint:** Iterate over run-length encoded array.  
**Time (next):** O(1) amortized.

---

## Week 10 — Mock Heavy Week + Weak-Spot Recovery

**Mon–Fri:** See main plan. Also practice:

### BONUS Google-Specific Hard Problems

#### 1. 68. Text Justification [Hard]
**Pattern:** String manipulation + greedy  
**Hint:** Fit words into lines. Justify with spaces. Hard part: distributing spaces.  
**Approach:** Greedy fit words into lines, then justify each line.  
**Time/Space:** O(n) / O(n).  
**Why SRE:** Log formatting? Less common but tests problem-solving.

---

#### 2. 297. Serialize and Deserialize Binary Tree [Hard] ⭐
**Pattern:** Tree + DFS + design  
**Hint:** Pre-order DFS. Null = marker. Deserialize by building tree from pre-order.  
**Approach:**
```python
class Codec:
    def serialize(self, root):
        def dfs(node):
            if not node:
                return 'null'
            return str(node.val) + ',' + dfs(node.left) + ',' + dfs(node.right)
        return dfs(root)
    
    def deserialize(self, data):
        vals = data.split(',')
        self.idx = 0
        
        def dfs():
            if vals[self.idx] == 'null':
                self.idx += 1
                return None
            node = TreeNode(int(vals[self.idx]))
            self.idx += 1
            node.left = dfs()
            node.right = dfs()
            return node
        
        return dfs()
```
**Time/Space:** O(n) / O(n).

---

#### 3. 208. Implement Trie (Prefix Tree) [Medium] ⭐
**Pattern:** Tree + design  
**Hint:** Tree of characters. Each node = dict of children.  
**Approach:**
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_word = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.is_word = True
    
    def search(self, word):
        node = self.root
        for c in word:
            if c not in node.children:
                return False
            node = node.children[c]
        return node.is_word
    
    def startsWith(self, prefix):
        node = self.root
        for c in prefix:
            if c not in node.children:
                return False
            node = node.children[c]
        return True
```
**Time (insert/search):** O(m) where m = word length.  
**Space:** O(ALPHABET_SIZE * N).

---

#### 4. 528. Random Pick with Weight [Medium]
**Pattern:** Binary search + prefix sum  
**Hint:** Prefix sum = cumulative weight. Binary search on prefix to pick.  
**Approach:**
```python
class Solution:
    def __init__(self, w):
        self.prefix = []
        cumsum = 0
        for weight in w:
            cumsum += weight
            self.prefix.append(cumsum)
        self.total = cumsum
    
    def pickIndex(self):
        import random, bisect
        target = random.randint(1, self.total)
        return bisect.bisect_left(self.prefix, target)
```
**Time (init):** O(n). **Time (pickIndex):** O(log n).

---

#### 5. 472. Concatenated Words [Hard]
**Pattern:** Trie + DFS  
**Hint:** Word is concat if it's made of ≥2 other words. Use trie + DP.  
**Approach:** Build trie of all words. For each word, DP check if concat.  
**Time/Space:** O(n * m²) / O(n*m).

---

#### 6. 317. Shortest Distance from All Buildings [Hard]
**Pattern:** Multi-source BFS  
**Hint:** BFS from each empty land → distance to all buildings. Sum distances.  
**Approach:** For each building, BFS to all lands. Track sum + count of buildings visited.  
**Time/Space:** O(m*n*(m+n)) / O(m*n).

---

#### 7. 1010. Pairs of Songs With Total Durations Divisible by 60 [Medium]
**Pattern:** Hashing  
**Hint:** (a + b) % 60 = 0 ⟺ (a % 60 + b % 60) % 60 = 0.  
**Approach:**
```python
count = [0] * 60
result = 0
for t in time:
    remainder = t % 60
    complement = (60 - remainder) % 60
    result += count[complement]
    count[remainder] += 1
return result
```
**Time/Space:** O(n) / O(60).

---

#### 8. 2015. Average of Levels in Binary Tree [Medium] (Variant)
**Pattern:** Tree + queue  
**Hint:** Level-order traversal. Avg per level.  
**Time/Space:** O(n) / O(w) where w = max width.

---

#### 9. 273. Integer to English Words [Hard]
**Pattern:** String manipulation  
**Hint:** Break number into groups (billions, millions, thousands, ones). Map each group.  
**Approach:** Build lookup tables, then process groups.  
**Time/Space:** O(log n) / O(1).

---

#### 10. 341. Flatten Nested List Iterator [Medium]
**Pattern:** Iterator + stack  
**Hint:** DFS on nested structure. Yield integers in order.  
**Approach:**
```python
class NestedIterator:
    def __init__(self, nestedList):
        self.stack = [iter(nestedList)]
    
    def next(self):
        self.hasNext()
        return next(self.stack[-1])
    
    def hasNext(self):
        while self.stack:
            try:
                ele = next(self.stack[-1])
                if isinstance(ele, int):
                    self.stack.append(iter([ele]))
                    return True
                self.stack.append(iter(ele.getList()))
            except StopIteration:
                self.stack.pop()
        return False
```
**Time (next):** O(1) amortized. **Time (hasNext):** O(1) amortized.

---

## Stop Signals — Apply When

✅ **350+ mediums solved** (currently 241 → +110)
✅ **30+ hards solved** (currently 16 → +14)
✅ **5+ timed mocks completed at >70% solve rate**
✅ **LRU + LFU + Median Stream + Course Schedule II implementable from blank file**
✅ **Can verbalize why heap > sort for top-K under streaming**
✅ **All Week 9 design problems = muscle memory**

---

## Apply To (In Order)

1. **ML Compute SRE (Mountain View / Raleigh)** — Best fit. 2-yr min. ~$147–211K.
2. **SRE Photos/Data Cloud** — 1-yr min. Easier bar.
3. **AI SRE Seattle** — Stretch. Your niche. Apply anyway.
4. **General SRE** — If all above reject.

---

## GitHub Push Strategy

After each problem:

```bash
git add lc_hints_sre.md
git commit -m "Week N: [Pattern] — [Problem] hints + workarounds"
git push
```

Repo name: `lc-hints-sre`
Link in resume: "**See my LeetCode hints repo** for patterns + workarounds."

---

**Last update:** Week of May 4, 2026.