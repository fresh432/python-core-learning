# LeetCode 1664 生成平衡数组的方案数（复习）

## 我的思路（5 分钟）
- 预处理 odd_sum / even_sum，遍历中滚动维护 o_prev / e_prev（删点前的奇偶前缀和），删点后奇偶翻转所以用前缀和与原总和重新拼接，两类删点各判一次相等，ans += 条件 的 bool 累加。零调试一次通过。

## 代码
```python
class Solution:
    def waysToMakeFair(self, nums: list[int]) -> int:
        odd_sum = sum(nums[1::2])
        even_sum = sum(nums[::2])
        ans, o_prev, e_prev = 0, 0, 0
        for i, num in enumerate(nums):
            ans += i % 2 == 1 and odd_sum - o_prev + e_prev - num == even_sum - e_prev + o_prev
            ans += i % 2 == 0 and odd_sum - o_prev + e_prev == even_sum - e_prev + o_prev - num
            o_prev += num if i % 2 == 1 else 0
            e_prev += num if i % 2 == 0 else 0
        return ans
```

## 教训
- 复习：（20 → 5），"枚举分割点 + 前缀和重新拼接"的套路已熟悉。
- 写式子前先明确两半归属：删点前保持原奇偶（o_prev/e_prev），删点后奇偶互换，写表达式时只让"被删的 num 所在侧"减掉 num，就不会乱。