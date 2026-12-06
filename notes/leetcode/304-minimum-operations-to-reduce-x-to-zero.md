# LeetCode 1658 将 x 减到 0 的最小操作数

## 我的思路（45分钟）
- 题意：求使用最少头尾数字累加得到 x
- 前35分钟：前缀和，统计前缀和后，定住左边前缀和，二分查找右边后缀和（两个前缀和相减得到），遍历所有前缀和得到最小操作数。通过但 O(n log n) 偏高
- 看答案10分钟：转换成求最大连续窗口，先统计数组总和，用总和减去 x 得到要留下的总数 total；题目变成"找总和为 total 的最大窗口长度"；滑动窗口 O(n) 求最大窗口长度，再用 n 减去最大窗口长度即得最小操作数

## 代码（滑动窗口版）
```python
class Solution:
    def minOperations(self, nums: list[int], x: int) -> int:
        total = sum(nums)
        if total < x:
            return -1
        target = total - x          # 留下的中间窗口目标和
        l = 0
        cnt = 0
        max_len = -1
        for r, num in enumerate(nums):
            cnt += num
            while cnt > target:     # 收缩左边界
                cnt -= nums[l]
                l += 1
            if cnt == target:
                max_len = max(max_len, r - l + 1)
        return len(nums) - max_len if max_len != -1 else -1
```

## 教训
- 看到"从头尾取数凑 x 的最少次数" → 正难则反：转成"中间留连续窗口和为 sum-x 的最长长度"
- "两端操作"类问题的标准转化：去掉的部分在两端 ⇔ 留下的部分在中间连续，前缀和+二分能做，但滑动窗口 O(n) 更优
- 和 1004 对比：1004 是窗口内 0 计数 ≤ k（最长窗口），1658 是窗口和恰好等于 target（最长窗口），同为滑动窗口，约束不同