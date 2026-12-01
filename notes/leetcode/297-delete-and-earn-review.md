# LeetCode 740 删除并获得点数（复习）

## 我的思路（7分钟）
- 题意：选了一个数之后相邻数值的数字就不能再选，选 x 就要跳过 x-1 和 x+1。根据这个约束可以观察出是打家劫舍同类问题
- 转换成打家劫舍要先给这些数字"安家"：先对所有数字进行统计，按桶排序的方法按照下标映射到数组里，后面完全挪用打家劫舍的步骤

## 代码
```python
class Solution:
    def deleteAndEarn(self, nums: list[int]) -> int:
        max_num = max(nums)
        total = [0] * (max_num + 1)   # 给数字"安家"
        for num in nums:
            total[num] += num

        dp = [0] * (max_num + 1)
        dp[1] = total[1]
        for i in range(2, max_num + 1):
            dp[i] = max(dp[i - 1], dp[i - 2] + total[i])
        return dp[-1]
```

## 教训
- 复习: 7 分钟一遍过（33 → 7），"相邻冲突 → 值域聚合安家 → 打家劫舍"的转化链已熟悉