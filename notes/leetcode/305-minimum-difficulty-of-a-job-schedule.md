# LeetCode 1335 工作计划的最低难度

## 我的思路（50分钟）
- 题意本质：找分段后每段最大值的和的最小情况
- 前25分钟：想二分答案（但每段只算最大值，判定函数不好写）；又想到单调栈（只能拿到每段最大值，不清楚每段区间怎么算）；想不出
- 看答案25分钟：递归或 DP。递归传入 i, j 表示 i 天内完成前 j 项任务，倒着递归，枚举最后一天做几项任务，用最后一天任务中的最大值加上 i-1 天内完成前 k 项任务的结果，取最小返回；只剩一天时返回剩余任务的最大值。DP 版从下往上填表同理，但具体实现暂时没看懂

## 代码（记忆化递归）
```python
from functools import cache

class Solution:
    def minDifficulty(self, jobDifficulty: list[int], d: int) -> int:
        n = len(jobDifficulty)
        if n < d:
            return -1

        @cache
        def dfs(i, j):                    # i 天完成前 j+1 项任务的最小难度
            if i == 0:                    # 只剩一天：一天内做完前 j+1 项
                return max(jobDifficulty[:j + 1])
            res, mx = inf, 0
            for k in range(j, i - 1, -1): # 枚举最后一天做 k..j 这些任务
                mx = max(mx, jobDifficulty[k])
                res = min(res, dfs(i - 1, k - 1) + mx)
            return res

        return dfs(d - 1, n - 1)
```

## 关键
- 状态：dfs(i, j) = i 天内完成前 j+1 项任务的最小难度；答案是 dfs(d-1, n-1)
- 转移：枚举最后一天做的任务区间 [k..j]，难度 = max(jobDifficulty[k..j]) + dfs(i-1, k-1)
- 边界：i == 0 时返回前 j+1 项的最大值（一天内全做）

## 教训
- 看到"分 d 段、每段取最大值求和最小" → 区间分段 DP（枚举最后一段的划分点），不是二分答案（每段只取 max 导致判定函数无法贪心）
- 自己卡在二分答案和单调栈的原因："段代价是非加性的 max"时，二分+贪心判定失效，分段的题先想"枚举最后一段"的区间 DP 套路（与 312 戳气球"枚举最后操作"同宗）
