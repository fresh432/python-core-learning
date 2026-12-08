# LeetCode 1658 将 x 减到 0 的最小操作数（复习）

## 我的思路（10分钟）
- 题意：用最少操作数从头尾拿数字凑出 x。问题转换成：求最长连续子数组总和为 total - x 的长度，数组总长度减去该长度就是最少操作数
- 滑动窗口：先求数组总数 total，得到 target = total - x；遍历数组累计窗口和，窗口和大于 target 时缩短左边界，等于 target 时更新最长子数组长度；最后判断最长子数组长度是否更新过，没更新过说明无解返回 -1，否则返回总长度减子数组长度

## 代码
```python
class Solution:
    def minOperations(self, nums: list[int], x: int) -> int:
        total = sum(nums)
        if total < x:
            return -1
        target = total - x
        l, cnt, ans = 0, 0, -1
        for r, num in enumerate(nums):
            cnt += num
            while cnt > target:
                cnt -= nums[l]
                l += 1
            if cnt == target:
                ans = max(ans, r - l + 1)
        return len(nums) - ans if ans != -1 else -1
```

## 教训
- 复习： 10 分钟一遍过（45 → 10），"两端操作 ⇔ 中间连续窗口"的正难则反转化已熟悉