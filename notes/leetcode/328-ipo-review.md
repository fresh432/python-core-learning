# LeetCode 502 IPO（复习）

## 我的思路（6分钟）
- 用一个堆存当前总资金下可选的项目利润；先按项目启动资金给项目利润排好序
- 利用单调索引对目前可用的项目进行解锁入堆；弹出当前最高利润加入 w 中；可选项目为空说明无法继续选择更多项目，直接返回
- 整体开始前加剪枝：初始本金已经大于最高要求的启动资金时，所有项目都可选，直接返回利润最大的 k 个加上 w

## 代码
```python
class Solution:
    def findMaximizedCapital(self, k: int, w: int, profits: list[int], capital: list[int]) -> int:
        if w >= max(capital):                    # 剪枝：所有项目都开得动
            return w + sum(nlargest(k, profits))

        pairs = sorted(zip(capital, profits))    # 按启动资金排序
        heap = []
        n = len(capital)
        i = 0
        for _ in range(k):
            while i < n and w >= pairs[i][0]:    # 单调索引解锁入堆
                heappush(heap, -pairs[i][1])
                i += 1
            if not heap:
                break
            w -= heappop(heap)                   # 取最大利润
        return w
```

## 教训
- 复习：6 分钟一遍过（40 → 6），"排序 + 单堆 + 指针按需入堆 + 全局剪枝"全部独立写出
