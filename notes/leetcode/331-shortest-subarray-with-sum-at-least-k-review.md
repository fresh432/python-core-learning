# LeetCode 862 和至少为 K 的最短子数组（复习）

## 我的思路（4分钟）
- 维护一个单调队列存前缀和及其对应下标；遍历数组获得前缀和
- 判断当前前缀和与队头前缀和的差是否 ≥ k，大于等于就弹出队头并更新最短长度
- 新前缀入队前先优化尾部：尾部比新前缀大的就弹出，更早的前缀和比新来的更大，可能会因为这个旧前缀挡住后续更小且更近的前缀，导致无法触发结算、找不到最优
- 和 1425 的队列结构一样：都是单调队列维护候选最值，再直接与有效窗口内的最值更新，1425 存窗口 max 给 dp 用，862 存递增前缀和给差值用，本质都是利用单调性实现 O(1) 查询

## 代码
```python
class Solution:
    def shortestSubarray(self, nums: List[int], k: int) -> int:
        queue = deque()
        s, ans = 0, inf
        queue.append((s, -1))            # 空前缀和，下标 -1
        for r, num in enumerate(nums):
            s += num
            while queue and s - queue[0][0] >= k:   # 队头结算
                tmp = queue.popleft()
                ans = min(ans, r - tmp[1])
            while queue and queue[-1][0] >= s:      # 队尾弹尾，维护递增
                queue.pop()
            queue.append((s, r))
        return ans if ans != inf else -1
```

## 教训
- 复习 4 分钟一遍过（26 → 4），单调队列的 O(1) 最值查询本质已熟悉