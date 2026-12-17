# LeetCode 1606 处理请求最多的服务器

## 我的思路（55分钟）
- 前45分钟思路：
  - cnts 列表存每台服务器调用次数，max_cnt 维护最大请求数，heap 维护 busy 服务器，数组 m 维护每台机器是否可用。
  - 遍历所有请求：
    - 先释放 busy 堆顶已处理完的服务器并标记可用
    - 通过取模得到本次请求的目标位置 m_i
    - 遍历 k 次判断 (m_i + k) % k 位置的服务器是否可用，可用则更新 m_i，不可用则跳过。
    - 得到处理服务器后把结束时间和下标存入 busy 堆、标记不可用、计数加一并更新最大请求次数。
  - 全部处理完再遍历 cnts，把计数等于 max_cnt 的服务器加入 ans。结果差 3 个用例超时，每次都要遍历一圈机器找空闲，服务器数量大时 O(k) 扛不住
- 尝试各种加速空闲查找的方法始终想不到，然后看答案10分钟：
  - 空闲服务器也用 free 堆维护。初始时 free 堆存真实下标，后续加入时存虚拟下标。
  - 整体思路与我一致，只是把"循环遍历找空闲"改成"从 free 堆直接弹堆顶再取模得真实下标"。
  - busy 堆顶元素空闲后，把服务器下标虚拟化再入 free 堆
  - 虚拟化公式：i + (j - i) % k，根据"下一次循环到 j 这台服务器的距离"定位虚拟下标，实现环形处理请求

## 代码
```python
import heapq

class Solution:
    def busiestServers(self, k: int, arrival: list[int], load: list[int]) -> list[int]:
        n = len(arrival)
        if k >= n:
            return [i for i in range(n)]

        max_cnt = 0
        free = [i for i in range(k)]     # 空闲堆：小顶堆（虚拟下标排序）
        busy = []                        # 忙碌堆：(结束时间, 真实下标)
        cnts = [0] * k
        ans = []

        for i, (t, d) in enumerate(zip(arrival, load)):
            # 释放所有已完成请求的服务器
            while busy and busy[0][0] <= t:
                _, j = heapq.heappop(busy)
                # 虚拟化：保证从 i 开始顺时针找时 j 排最前
                heapq.heappush(free, i + (j - i) % k)

            if not free:
                continue                 # 无可用服务器，跳过

            j = heapq.heappop(free) % k    # 弹虚拟下标，取模还原真实下标
            heapq.heappush(busy, (t + d, j))
            cnts[j] += 1
            if cnts[j] > max_cnt:
                max_cnt = cnts[j]
                ans = [j]
            elif cnts[j] == max_cnt:
                ans.append(j)

        return ans
```

## 关键
- 双堆调度模型：busy 堆按结束时间管理（小顶堆），free 堆按虚拟下标管理（小顶堆）
- 虚拟下标的妙处：i + (j - i) % k 把环形选择转化为偏移量排序，从请求 i 的视角，服务器 j 的虚拟值越小越先被选中，弹堆后 % k 还原真实下标
- 每次请求均摊 O(log k)，彻底消除 O(k) 遍历

## 教训
- 看到"环形服务器分配/带释放时间的任务调度" → 双堆：busy 堆按结束时间 + free 堆按虚拟下标
- 自己超时的根源：每次请求都线性遍历 k 台找空闲，"查找下一个空闲元素"这种操作必须想到用堆把 O(k) 降到 O(log k)，这是调度类题的标配优化
- 虚拟下标 i + (j - i) % k 是环形问题的堆适配技巧：把"从 i 开始顺时针"转化为"相对偏移量排序"
- 与 630 对比：630 是"反悔堆"（选错了换掉），1606 是"双堆状态分离"（busy/free 各自成堆）