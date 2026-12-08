# LeetCode 1248 统计「优美子数组」

## 我的思路（35分钟）
- 题意：找恰好包含 k 个奇数的连续子数组的组合数
- 前10分钟：以为是简单滑动窗口，给奇数计数、达到 k 就把组合数加一，然后发现结果不对，k 个奇数窗口内最前面的奇数的前缀也要考虑
- 中间10分钟：改用队列存奇数下标，prev 维护最近被弹出的奇数下标；队列中奇数达到 k 时就可以加组合数，组合数 = 当前队列最前面的奇数下标 - 前缀奇数下标，这样在右边界拓展时每次加上左边所有的组合情况；队列中奇数下标超过 k 时弹出队首奇数下标更新到 prev
- 思路没问题，但更新前缀奇数下标时搞错了：把前缀下标的更新写成了"前缀窗口的大小"，导致每次更新后的前缀下标实际是窗口大小，组合计数出错；花10分钟调试无果，最后花5分钟查 AI 才发现

## 代码
```python
from collections import deque

class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        ans = 0
        queue = deque()      # 存奇数下标
        prev = 0             # 起点下界（上一个被弹出的奇数下标 + 1）

        for i, num in enumerate(nums):
            if num % 2:
                queue.append(i)

            if len(queue) > k:              # 奇数超量，弹出最左奇数
                prev = queue.popleft() + 1

            if len(queue) == k:             # 恰好 k 个奇数：起点可在 (prev, queue[0]] 任选
                ans += queue[0] - prev + 1

        return ans
```

## 关键
- 队列存奇数下标；当队列恰好 k 个奇数时，以 i 结尾的优美子数组有 queue[0] - prev + 1 个，起点在 (prev, 第一个奇数] 区间内任选，每个起点都恰好包含这 k 个奇数
- prev 的语义是"起点下界"：奇数超量弹出队首后，prev = 弹出下标 + 1，保证新区间的起点在弹出的奇数之后

## 教训
- 看到"恰好 k 个奇数/0/某类元素的子数组个数" → 队列存该类元素下标 + prev 起点计数（queue[0] - prev + 1）
- 本次 bug 的根源：prev 的更新必须来自"被弹出元素的下标"，写成窗口大小就丢失了位置语义