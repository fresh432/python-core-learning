# LeetCode 1425 带限制的子序列和

## 我的思路（50分钟）
- 前15分钟：看错限制，以为是"相邻两数值之差小于 k"，返回与预期不符，重看题干才发现是"每个下标可跳过 0~k 个元素"
- 后25分钟：类 LIS 的 DP，dp[i] 表示以第 i 个数字结尾的序列的最大和，遍历前 k 个元素转移：dp[i] = max(dp[i], dp[i-j] + nums[i])。超时
- 看答案10分钟：单调队列优化，每次更新 dp[i] 其实是取"前 k 个中的最大 dp"拼接，维护 k 窗口内的最大 dp 候选队列（单调递减，队首即最大）；dp[i] 入队；队首下标超出前 k 窗口范围则弹出；动态维护 ans

## 代码
```python
class Solution:
    def constrainedSubsetSum(self, nums: list[int], k: int) -> int:
        n = len(nums)
        dp = nums[:]
        queue = deque()              # 单调递减：队首 = 前 k 窗口内最大 dp
        ans = dp[0]
        queue.append((0, dp[0]))

        for i in range(1, n):
            dp[i] = max(dp[i], queue[0][1] + nums[i])
            while queue and queue[-1][1] <= dp[i]:   # 维护递减
                queue.pop()
            queue.append((i, dp[i]))
            if queue[0][0] <= i - k:                 # 队首滑出 k 窗口
                queue.popleft()
            ans = max(ans, dp[i])
        return ans
```

## 关键
- 转移：dp[i] = max(nums[i], 队首最大 dp + nums[i])，不选（另起序列）或选（拼接窗口内最优）
- 队列存（下标， dp 值），下标用于窗口越界弹出

## 教训
- 看到"可跳 0~k 个的最大子序列和" → dp + 单调队列维护前 k 最大转移值
- 与 300 对比：300 的转移约束是"值更小"（值约束 → 二分 O(n log n)），1425 的约束是"前 k 个"（位置约束 → 单调队列 O(n)），转移约束的类型决定优化武器