# LeetCode 1606 处理请求最多的服务器（复习）

## 我的思路（7分钟）
- 用两个堆分别维护空闲服务器 free 和忙碌服务器 busy
- 遍历所有请求：先弹出 busy 堆中已处理完请求的服务器，将该服务器下标虚拟化（i + (j-i) % k）后加入 free 堆，保证服务器按环形方式正确选择
- 没有空闲服务器则跳过本次请求；有则从 free 堆顶取出下标，因之前虚拟化处理过，需先对 k 取模得到真实服务器下标
- 最后把本次请求的结束时间和服务器下标一起入 busy 堆，更新该服务器的处理次数计数、最多请求次数和满足条件的服务器列表

## 代码
```python
import heapq

class Solution:
    def busiestServers(self, k: int, arrival: list[int], load: list[int]) -> list[int]:
        busy = []
        free = list(range(k))
        max_cnt = 0
        cnt = [0] * k
        ans = []

        for i, (t, d) in enumerate(zip(arrival, load)):
            while busy and busy[0][0] <= t:        # 释放已完成的服务器
                _, j = heapq.heappop(busy)
                heapq.heappush(free, i + (j - i) % k)  # 虚拟化入空闲堆
            if not free:
                continue
            j = heapq.heappop(free) % k            # 取模还原真实下标
            heapq.heappush(busy, (t + d, j))
            cnt[j] += 1
            if cnt[j] > max_cnt:
                max_cnt = cnt[j]
                ans = [j]
            elif cnt[j] == max_cnt:
                ans.append(j)
        return ans
```

## 教训
- 复习： 7 分钟一遍过（55 → 7），双堆调度 + 虚拟下标已熟悉