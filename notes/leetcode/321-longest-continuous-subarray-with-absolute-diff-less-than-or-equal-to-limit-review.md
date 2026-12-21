# LeetCode 1438 绝对差不超过限制的最长连续子数组（复习）

## 我的思路（5分钟）
- 维护两个单调队列，存当前窗口内的最大值候选和最小值候选
- 每次遍历数字时：先按当前数字优化两个队列的尾部（弹出比它差的数据），再把该数字和对应下标存入两个队列
- 如果当前窗口内最大值与最小值之差超过限制值，就收缩窗口左边界，把两个队列中过期的头部元素弹出，直到差值恢复到限制内，最后更新窗口最大长度

## 代码
```python
class Solution:
    def longestSubarray(self, nums: list[int], limit: int) -> int:
        min_num = deque()      # 递增：队首 = 窗口最小值
        max_num = deque()      # 递减：队首 = 窗口最大值
        ans, j = 0, 0

        for i, num in enumerate(nums):
            while min_num and min_num[-1][1] >= nums[i]:
                min_num.pop()
            while max_num and max_num[-1][1] <= nums[i]:
                max_num.pop()
            min_num.append((i, nums[i]))
            max_num.append((i, nums[i]))

            while max_num[0][1] - min_num[0][1] > limit:
                if j == max_num[0][0]:     # 队首过期（下标 == 左边界）
                    max_num.popleft()
                if j == min_num[0][0]:
                    min_num.popleft()
                j += 1
            ans = max(ans, i - j + 1)
        return ans
```

## 教训
- 复习：5 分钟一遍过（35 → 5），双单调队列 + 按左边界顺序收缩已掌握