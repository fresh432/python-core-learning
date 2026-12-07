# LeetCode 1335 工作计划的最低难度（复习）

## 我的思路（50分钟）
- 前22分钟：递归法
  - 每次递归遍历当天可以选择完成的工作量，把这天工作量中的最大难度保存，用它加上"剩余天数完成剩余工作"的最小难度之和，剩余工作和剩余天数传给下一层递归，维护最小总和
- 后28分钟：DP 解法
  - 二维状态数组 dp[i][j]（i 为第 i 天、j 为前 j+1 项工作）。初始化第 0 天（第一天）的行为"当前前缀工作的最大难度"（只剩一天时完成剩余工作的难度）。从第 1 天开始遍历，倒序遍历剩余工作（表示这天完成的工作），维护当天最大难度 mx，更新 dp[i][j] = min(dp[i][j], dp[i-1][k-1] + mx)
- 卡住的点：没想到 dp 更新要依赖"当前天数左边"的 dp 结果，一直不能通过。看答案发现少了一层遍历，需要先正序遍历当前工作总数，再按总数倒序遍历这天完成的工作（先更新左边再更新右边）。DP 三层遍历：第一层正序天数，第二层正序工作总数，第三层按总数倒序枚举当天完成的工作

## 代码（记忆化递归版）
```python
class Solution:
    def minDifficulty(self, jobDifficulty: list[int], d: int) -> int:
        n = len(jobDifficulty)
        if n < d:
            return -1

        @cache
        def dfs(i, j):                        # i 天内完成前 j+1 项的最小难度
            if i == 0:
                return max(jobDifficulty[:j + 1])
            res = inf
            mx = 0
            for k in range(j, i - 1, -1):     # 枚举最后一天做 k..j
                mx = max(mx, jobDifficulty[k])
                res = min(res, dfs(i - 1, k - 1) + mx)
            return res

        return dfs(d - 1, n - 1)
```

## 代码（DP版）
```python
class Solution:
    def minDifficulty(self, jobDifficulty: list[int], d: int) -> int:
        n = len(jobDifficulty)
        if n < d:
            return -1

        dp = [[inf] * n for _ in range(d)]
        mx = 0
        for j in range(n):                    # 初始化：第 0 天（一天）做完前缀
            mx = max(mx, jobDifficulty[j])
            dp[0][j] = mx
        for i in range(1, d):                 # 第一层：正序天数
            for j in range(i, n):             # 第二层：正序工作总数（保证每天至少一项）
                mx = 0
                for k in range(j, i - 1, -1): # 第三层：倒序枚举当天完成的工作
                    mx = max(mx, jobDifficulty[k])
                    dp[i][j] = min(dp[i][j], dp[i - 1][k - 1] + mx)
        return dp[-1][-1]
```

## 关键
- 转移：dp[i][j] = min over k（第 k..j 项在第 i 天做）: dp[i-1][k-1] + max(jobDifficulty[k..j])
- 三层循环的依赖链：dp[i][j] 依赖 dp[i-1][k-1]（k-1 < j，前一天更少的进度），所以 k 倒序保证 k-1 的左边值已更新

## 教训
- 看到"分 d 段、每段取 max 求和最小" → 区间分段 DP（枚举最后一段），不要二分答案（段代价是 max，无法贪心判定）
- 上次标记的"DP 填表版没看懂"这次攻克，三层循环结构：天数正序 × 工作总数正序 × 当天工作量倒序，依赖方向决定遍历顺序
- 与 312 戳气球对比：同宗"枚举最后一段"模式，312 按区间长度扩、1335 按天数 × 进度展开