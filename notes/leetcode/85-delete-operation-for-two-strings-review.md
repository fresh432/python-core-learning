# LeetCode 583 两个字符串的删除操作（复习）

## 我的思路（6分钟）
- 题意：最小删除步数使两字符串相等，本质就是最长公共子序列
- 二维 DP，每个维度代表一个字符串的长度；遍历两个字符串的不同长度，获取相等时所需删除的操作数
- 转移由每次遍历时两字符串结尾字符决定：字符相等则继承两字符前字符串长度的状态（操作数不变）；不相等则继承删除操作数更少的那一边增长前的状态，再加这次删除的 1 步，最后返回 dp[-1][-1]
- 和 712 对比：712 只是把删除代价从 1 换成了 ASCII 码值，只有初始化和不等时代价累计改成了 ASCII 累加

## 代码
```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        n1, n2 = len(word1), len(word2)
        dp = [[0] * (n2 + 1) for _ in range(n1 + 1)]

        for i in range(1, n1 + 1):        # 边界：空串匹配另一串 = 全删
            dp[i][0] = dp[i - 1][0] + 1
        for j in range(1, n2 + 1):
            dp[0][j] = dp[0][j - 1] + 1

        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                if word1[i - 1] == word2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    dp[i][j] = min(dp[i - 1][j], dp[i][j - 1]) + 1
        return dp[-1][-1]
```

## 教训
- 复习： 6 分钟一遍过， 已掌握