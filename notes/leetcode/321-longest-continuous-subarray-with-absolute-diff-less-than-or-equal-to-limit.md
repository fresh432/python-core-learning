# LeetCode 1438 绝对差不超过限制的最长连续子数组

## 我的思路（35分钟）
- 用两个单调队列分别存窗口中的候选最大值（单调递减）和候选最小值（单调递增）
- 每次拓展窗口：先让两个最值候选队列"消化"当前数字（从队尾弹出比它差的数据），再把当前数字的下标和数值入两队列
- 判断当前最大值与最小值之差是否超限制。卡在这里：以为要二选一弹数字（比较弹哪个队列收益更大），感觉不对劲；查找 AI 才发现，只要按顺序弹出当前左窗口边界的元素即可，不是二选一
- 最后用右边界减左边界更新最长子数组长度

## 代码
```python
from collections import deque

class Solution:
    def longestSubarray(self, nums: list[int], limit: int) -> int:
        min_num = deque()   # 递增：队首 = 窗口最小值
        max_num = deque()   # 递减：队首 = 窗口最大值
        n = len(nums)
        ans = 0
        j = 0
        for i in range(n):
            while min_num and min_num[-1][1] > nums[i]:
                min_num.pop()
            while max_num and max_num[-1][1] < nums[i]:
                max_num.pop()
            min_num.append((i, nums[i]))
            max_num.append((i, nums[i]))

            while max_num[0][1] - min_num[0][1] > limit:
                # 按顺序弹出左边界 j（在两个队首都弹）
                if max_num[0][0] == j:
                    max_num.popleft()
                if min_num[0][0] == j:
                    min_num.popleft()
                j += 1
            ans = max(ans, i - j + 1)
        return ans
```

## 教训
- 看到"窗口内极差 ≤ limit 的最长子数组" → 双单调队列（递减存最大候选、递增存最小候选）+ 按左边界顺序收缩
- 本次卡点：把"收缩"想成"选队列"，滑动窗口的收缩永远按左边界顺序推进，"弹哪个"是队首判断（下标 == j），不是收益比较