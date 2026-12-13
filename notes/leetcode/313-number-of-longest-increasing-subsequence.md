# LeetCode 673 最长递增子序列的个数

## 我的思路（50分钟）
- 前30分钟：想沿用 300 的二分+g 数组找最长子序列，同时统计每个长度的个数存到另一个数组。但很多情况处理不了，比如一个长度为 3 的子序列里有几个尾部比长度为 4 的某些子序列尾部元素大时就不能计数，太麻烦，放弃
- 看答案20分钟（DP 版）：
  - 额外维护 count 数组存"以 i 结尾、长度为 dp[i] 的子序列个数"。
  - 遍历 j < i，nums[i] > nums[j] 时：若 dp[j]+1 > dp[i]，则 dp[i] = dp[j]+1、count[i] = count[j]（继承拼接来源的个数）
  - 若 dp[j]+1 == dp[i]，则 count[i] += count[j]（另一条同长度线路累加）。
  - 遍历完 j 后判断 dp[i] 与 max_len：超过则更新 ans = count[i]、max_len = dp[i]，等于则 ans += count[i]（又一条最长线路）
- DP 法看懂了大概，二分法的实现还没看懂，下次争取看懂做出来

## 代码
```python
class Solution:
    def findNumberOfLIS(self, nums: list[int]) -> int:
        n, ans, max_len = len(nums), 0, 0
        dp = [1] * n          # 以 i 结尾的最长长度
        count = [1] * n       # 以 i 结尾、长度为 dp[i] 的子序列个数

        for i in range(n):
            for j in range(i):
                if nums[i] > nums[j]:
                    if dp[j] + 1 > dp[i]:     # 更长的拼接：继承个数
                        dp[i] = dp[j] + 1
                        count[i] = count[j]
                    elif dp[j] + 1 == dp[i]:  # 同长度拼接：累加个数
                        count[i] += count[j]
            if dp[i] > max_len:               # 发现新最长：重置答案计数
                max_len = dp[i]
                ans = count[i]
            elif dp[i] == max_len:            # 又一条最长线路：累加
                ans += count[i]
        return ans
```

## 关键
- 转移两个分支：> 继承（count[i] = count[j]）、== 累加（count[i] += count[j]）
- 答案更新也有两个分支：发现更长重置 ans，等长累加 ans

## 教训
- 看到"最长递增子序列的个数" → dp + count 双数组（O(n²)）
- 自己卡死的点：想在二分框架里塞计数，本质是 g 数组只保留"最优尾部"丢掉了计数信息，信息不够的状态设计必然漏情况
- 待办：二分法实现（个数统计的 O(n log n) 版本）还没看懂，列入清单
