# LeetCode 712 两个字符串的最小 ASCII 删除和

## 我的思路（40分钟）
- 题意：找最小删除的 ASCII 值使两字符串相等
- 前15分钟：理解错题意，以为是找"最多的公共元素"（先统计后求差），答案不对；再看题目才发现是最长公共子序列
- 又花15分钟没想出来 LCS 怎么求；花10分钟看母题 583 想起来了：二维数组双层遍历两字符串，字符匹配时继承加上两字符前的结果，不相等时选 ASCII 更小的那边删除
- 状态转移：dp[i][j] = min(dp[i][j-1] + ord(s2[j-1]), dp[i-1][j] + ord(s1[i-1]))；最后 dp[-1][-1] 即最小删除 ASCII 总和；遍历前先初始化第一行和第一列为"另一字符串为空时删除所需的 ASCII 值"

## 代码
```python
class Solution:
    def minimumDeleteSum(self, s1: str, s2: str) -> int:
        n1, n2 = len(s1), len(s2)
        dp = [[0] * (n2 + 1) for _ in range(n1 + 1)]

        # 边界：另一字符串为空时，全删
        for i in range(1, n1 + 1):
            dp[i][0] = dp[i - 1][0] + ord(s1[i - 1])
        for j in range(1, n2 + 1):
            dp[0][j] = dp[0][j - 1] + ord(s2[j - 1])

        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                if s1[i - 1] == s2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]          # 匹配：不删
                else:
                    dp[i][j] = min(dp[i][j - 1] + ord(s2[j - 1]),   # 删 s2 的
                                   dp[i - 1][j] + ord(s1[i - 1]))   # 删 s1 的
        return dp[-1][-1]
```

## 关键
- 本质：保留的公共部分必须构成子序列（相对顺序不变），删除代价 = 总 ASCII − 2×公共子序列 ASCII，直接对删除做 DP 与对 LCS 做 DP 等价
- 初始化第一行/第一列是边界：空串匹配任何串的代价是删掉另一串全部

## 教训
- 看到"使两字符串相等的最小代价" → LCS 家族（583 删次数 / 712 删 ASCII / 1143 求长度）