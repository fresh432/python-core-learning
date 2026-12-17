# LeetCode 1143 最长公共子序列（复习）

## 我的思路（16分钟）
- 前7分钟：二维 DP
  - dp[i][j] 模拟两字符串不同长度时最长子序列的长度
  - 遍历到字符相等时 dp[i][j] = dp[i-1][j-1] + 1 增加子序列长度
  - 不等时继承最长的那条路 dp[i][j] = max(dp[i-1][j], dp[i][j-1])
  - 最后 dp[-1][-1] 即最长子序列长度
- 后9分钟：空间优化成一维
  - 转移只依赖左上角和上边的元素，左边的元素一维不用处理
  - 每次更新前将当前位置状态临时存储（prev/tmp 轮转），下一个状态用它替代左上角，上边元素用该位置本身的 dp，省掉 i 维度

## 代码（二维版）
```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        n1, n2 = len(text1), len(text2)
        dp = [[0] * (n2 + 1) for _ in range(n1 + 1)]

        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
        return dp[-1][-1]
```

## 代码（一维空间优化版）
```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        n1, n2 = len(text1), len(text2)
        dp = [0] * (n2 + 1)

        for i in range(1, n1 + 1):
            prev = 0                       # 滚动保存"左上角"
            for j in range(1, n2 + 1):
                tmp = dp[j]                # 暂存"上边"旧值
                if text1[i - 1] == text2[j - 1]:
                    dp[j] = prev + 1       # 用左上角 +1
                else:
                    dp[j] = max(dp[j], dp[j - 1])   # 上 vs 左
                prev = tmp                 # 成为下一轮 j+1 的"左上角"
        return dp[-1]
```

## 教训
- 复习： 16 分钟，二维 + 一维双写法通过；一维压缩的 prev/tmp 轮转与 486 的空间优化同构，"依赖只来自上一行"是压缩 i 维的充要条件