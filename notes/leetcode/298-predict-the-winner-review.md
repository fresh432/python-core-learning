# LeetCode 486 预测赢家（复习）

## 我的思路（6分钟）
- 题意：判断是否存在先手最终得分超过后手的情况，把两者得分做差值维护净得分，双方都用对方的净得分来得到自己本轮行动后的净得分；净得分本质是两边得分的相对值，双方共用
- 前2分钟：记忆化递归
  - 模拟每层选择后将本次净得分传递给对手再计算
  - 递归从数组中间开始选择、向两边扩展选择面，得分向上传递给对手
- 后4分钟：DP
  - 净得分 dp[i][j] 依赖 dp[i+1][j] 和 dp[i][j-1]，所以 i 倒序、j 正序遍历
  - 用当前选择的数字减去对应依赖的上一轮对手净得分，得到本轮区间的最大净得分，完整区间的净得分就是先手净得分。
  - 空间优化：i 倒序且 j 的依赖始终在 j 左边、遍历时不会被破坏，所以省略 i 这一维，压缩成一维 O(n)

## 代码（记忆化递归）
```python
from functools import cache

class Solution:
    def predictTheWinner(self, nums: list[int]) -> bool:
        @cache
        def dfs(i, j):
            if i == j:
                return nums[i]
            return max(nums[i] - dfs(i + 1, j), nums[j] - dfs(i, j - 1))
        return dfs(0, len(nums) - 1) >= 0
```

## 代码（DP + 空间优化）
```python
class Solution:
    def predictTheWinner(self, nums: list[int]) -> bool:
        n = len(nums)
        dp = [0] * n
        for i in range(n - 1, -1, -1):
            dp[i] = nums[i]
            for j in range(i + 1, n):
                dp[j] = max(nums[i] - dp[j], nums[j] - dp[j - 1])
        return dp[-1] >= 0
```

## 教训
- 复习： 6 分钟双解法一遍过（45 → 6），"净得分 + 区间 DP + 一维压缩"的思路已熟悉