# LeetCode 712 两个字符串的最小 ASCII 删除和（复习）

## 我的思路（9分钟）
- DP 模拟两个字符串在不同长度下达到相等所需的删除代价
- 先对两个字符串分别为空的情况做行、列的删除代价初始化（空串匹配另一串 = 删掉另一串全部）
- 遍历两字符串元素：字符相等则不用删，继承加上这两个字符前的代价；否则选代价更小的转移：dp[i][j] = min(dp[i][j-1] + ord(s2[j-1]), dp[i-1][j] + ord(s1[i-1]))

## 代码
```python
class Solution:
    def minimumDeleteSum(self, s1: str, s2: str) -> int:
        n1, n2 = len(s1), len(s2)
        dp = [[0] * (n2 + 1) for _ in range(n1 + 1)]

        for i in range(1, n1 + 1):
            dp[i][0] = dp[i - 1][0] + ord(s1[i - 1])
        for j in range(1, n2 + 1):
            dp[0][j] = dp[0][j - 1] + ord(s2[j - 1])

        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                if s1[i - 1] == s2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    dp[i][j] = min(dp[i][j - 1] + ord(s2[j - 1]),
                                   dp[i - 1][j] + ord(s1[i - 1]))
        return dp[-1][-1]
```

## 教训
复习 9 分钟一遍过（40 → 9），LCS 删除代价 DP 已熟悉