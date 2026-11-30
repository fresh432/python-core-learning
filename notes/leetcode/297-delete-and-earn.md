# LeetCode 740 删除并获得点数

## 我的思路（33分钟）
- 前17分钟：只知道是 DP，应该先统计每个数字的价值，后面想不出
- 看提示说可以转换成打家劫舍，突然有了思路
- 后16分钟：先统计每个数字的价值（new_nums[num] += num）；拿数组中最大值构建一排"房子"；数值相邻的数字就是邻居；遍历这排房子用打家劫舍的状态转移 dp[i] = max(dp[i-1], dp[i-2] + new_nums[i])。

## 代码
```python
class Solution:
    def deleteAndEarn(self, nums: list[int]) -> int:
        max_num = max(nums)
        new_nums = [0] * (max_num + 1)   # "房子"：值 x 的总点数住在下标 x
        for num in nums:
            new_nums[num] += num

        dp = [0] * (max_num + 1)
        dp[1] = new_nums[1]
        for i in range(2, max_num + 1):
            dp[i] = max(dp[i - 1], dp[i - 2] + new_nums[i])
        return dp[-1]
```

## 关键
- 转化：取数字 x 就不能取 x-1 和 x+1（会连带删除）→ 等价于"相邻房子不能同时偷"
- 关键步骤：把"值域"变成"下标序列"，new_nums[x] = 所有 x 的点数之和，空值补 0
- dp[i] = max(不取 i, 取 i)：max(dp[i-1], dp[i-2] + new_nums[i])

## 教训
- 看到"取一个数就不能取相邻数" → 值域聚合 + 打家劫舍
- 和 198 对比：198 是原题打家劫舍（给定房子序列），740 是把数字映射成房子，但"什么时候该想到打家劫舍"需要题型识别训练（相邻冲突 + 取/不取最值）
- 自己 17 分钟只想到"先统计价值"，说明转化链（相邻删除 = 不能相邻选 = 打家劫舍）的第二环断了，这次记住：见到"选 x 就不能选 x±1"的信号立刻想到 198