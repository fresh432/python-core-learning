# LeetCode 930 和相同的二元子数组

## 我的思路（21分钟）
- 题意：找元素和恰好为 goal 的子窗口个数。第一反应用 atMost：子窗口和 ≤ goal 的个数 − ≤ goal-1 的个数 = 恰好 goal 的个数。atMost 用滑动窗口维护窗口和始终 ≤ target，通过
- 通过后花15分钟尝试其他方法：先试队列存下标法，但因为目标和可能为 0、队列法处理不了零值场景，放弃；看答案想起以前写过的哈希前缀和法，遍历数组同时累计前缀和 s，ans += prev[s - goal]，然后 prev[s] += 1；注意先给 prev[0] = 1 初始化。本质是把"目标和"转换成"匹配的前缀和个数"

## 代码（前缀和法）
```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        prev = defaultdict(int)
        prev[0] = 1                    # 空前缀初始化
        ans, s = 0, 0
        for x in nums:
            s += x                     # 当前前缀和
            ans += prev[s - goal]      # 之前有几个前缀和能凑出 goal
            prev[s] += 1
        return ans
```

## 代码（atMost 法）
```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        def atMost(target):
            res, cnt, l = 0, 0, 0
            for r, num in enumerate(nums):
                cnt += num
                while l <= r and cnt > target:
                    cnt -= nums[l]
                    l += 1
                res += r - l + 1
            return res
        return atMost(goal) - atMost(goal - 1)
```

## 教训
- "和恰好为 k 的子数组个数"有两套武器：atMost 差值法（通用，O(n)，但要处理边界）和前缀和+哈希（最经典，O(n)，prev[0]=1 初始化是关键）
- 队列存下标法的局限再次验证：目标和为 0 时无法定位，"计数可下标化"是队列法的前提，值为 0 或负数时失效
- 和 1248 对比：1248 是"奇数个数为 k"（atMost 与队列法都行），930 是"和为 k"（atMost 与前缀和都行），"恰好 k"问题先问：k 约束的是"个数"还是"数值和"？个数用 atMost 通用解，数值和用前缀和哈希最简
