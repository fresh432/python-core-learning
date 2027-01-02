# LeetCode 862 和至少为 K 的最短子数组（复习）

## 我的思路（8 分钟）
- 单调队列存（下标， 前缀和），初始塞入哨兵 (-1, 0)。每到一个新前缀和 s：
  - 先弹队头结算：s − queue[0][1] >= k 就更新答案并 pop——队头已匹配成功，留着只会让后续子数组更长，无复用价值；
  - 再弹队尾：队列尾部前缀和若比 s 大就 pop，保证队头始终最小，也避免旧的大前缀和挡住后续更小值的入队机会；
  - 最后当前 （下标， s) 入队。

## 代码
```python
class Solution:
    def shortestSubarray(self, nums: List[int], k: int) -> int:
        ans, s = inf, 0
        queue = deque()
        queue.append((-1, s))
        for index, num in enumerate(nums):
            s += num
            while queue and s - queue[0][1] >= k:
                tmp = queue.popleft()
                ans = min(ans, index - tmp[0])
            while queue and queue[-1][1] > s:
                queue.pop()
            queue.append((index, s))
        return ans if ans != inf else -1
```

## 教训
- 耗时轨迹 26（新题）→ 4（12-28）→ 8（今天），模式已稳定，"队头结算 + 队尾弹尾"的顺序已掌握
- 和 1425 做对比：两题都是"dp/前缀 + 单调队列"，但 1425 的队头存的是候选最优值（取 max 后参与转移），862 的队头存的是候选起点（被消费后即丢弃）。一个是"读队头"，一个是"吃队头"