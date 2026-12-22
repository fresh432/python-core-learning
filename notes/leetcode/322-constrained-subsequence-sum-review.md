# LeetCode 1425 带限制的子序列和（复习）

## 我的思路（10分钟）
- 单调队列存每个下标的前 k 个最大 dp 值候选；每次更新 dp 时直接用队头最大 dp 进行拼接：先用当前 dp 尝试优化队尾，再将队头过期 dp 值弹出
- 这样保证每个数字结尾时拿到的都是前 k 个数字中子序列总和最大的进行拼接；因为 dp 保存的是以每个数字结尾的子序列总和，返回 dp 的最大值
- 限制就是相邻两个下标不能相隔超过 k 个元素，即在 i − k 到 i 区间取最大拼接
- 坑：这次漏了初始化，应先初始化 dp 为原数组的切片，因为每个位置的初始子序列总和就是该位置自己的数值

## 代码
```python
class Solution:
    def constrainedSubsetSum(self, nums: list[int], k: int) -> int:
        n = len(nums)
        queue = deque()                 # 单调递减：队首 = 前 k 窗口内最大 dp
        dp = nums[:]                    # 初始化 = 原数组（自身可独立成序列）
        queue.append((0, dp[0]))

        for i in range(1, n):
            dp[i] = max(dp[i], queue[0][1] + nums[i])
            while queue and queue[-1][1] <= dp[i]:   # 维护递减
                queue.pop()
            queue.append((i, dp[i]))
            if i - queue[0][0] >= k:                 # 队首滑出 k 窗口
                queue.popleft()
        return max(dp)
```

## 教训
- 复习：10 分钟（50 → 10），整体思路已清晰，但初始化出错，"另起序列"型 dp 的初始化就是原数组本身