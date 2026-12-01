# LeetCode 486 预测赢家

## 我的思路（45分钟）
- 前30分钟各种方向都不对
  - 先以为要维护两位玩家的最大得分，但做不到一局游戏同时维护两个玩家的最大值
  - 又想在先手玩家的得分区间上二分，但写不了判定函数
  - 回到 DP，只关注先手能否赢、不关心最后得分，可以只维护一个先手净得分，但状态转移方程想不出
- 看答案10分钟（递归解法）：
  - 递归函数传入数组当前可拿数字的左右边界下标，只剩一个数字直接返回，否则返回取左边或取右边时先手净得分的最大值。
  - 净得分两边选手共用：每层按当前玩家为先手处理，把当前净得分算作对手的净得分，用本次选择的数值减去对手净得分来缩小差距，得到当前层选手的净得分。最初传入的一层就是先手，所以最后返回的就是先手净得分，判断是否 ≥ 0
- 又花5分钟看 DP 和空间优化：
  - i, j 代表当前可选范围，dp[i][j] 依赖下一层 dp[i+1][j-1]，所以 i 倒序、j 正序倒着更新
  - 选得分最大的处理与递归相同，当前选取的数字减去对应上一轮的净得分，最后返回完整窗口的 dp。
  - 空间优化：i 倒序且依赖 i+1 的状态，可以把这一维省略压缩到只用 dp[j]，倒序遍历的操作就等同于保留了上一轮的结果，转移方程简化成 dp[j] = max(nums[i] - dp[j], nums[j] - dp[j-1])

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

## 关键
- 核心转化：双人零和博弈压成单值递推，dfs(i, j) = 当前玩家从 [i, j] 能获得的最大净得分，"我拿了 nums[i] 后，对手在剩余区间能拿到的净得分"就是 dfs(i+1, j)，所以我的净得分 = nums[i] - dfs(i+1, j)
- 空间优化原理：i 倒序遍历且只依赖 i+1 行，dp[j] 在被覆写前恰好就是"上一轮"的值，nums[i] - dp[j] 用的是旧 dp[j]（即 dp[i+1][j]），nums[j] - dp[j-1] 用的是本轮已更新的 dp[j-1]（即 dp[i][j-1]）

## 教训
- 看到"轮流取数/博弈/先手能否赢" → 净得分区间 DP 或记忆化 DFS；判定是最终净得分 ≥ 0
- 前 30 分钟弯路的根源：想维护"两个玩家的得分"，双人零和博弈先想"差值"，其实双人得分之和是常数，一个值就够