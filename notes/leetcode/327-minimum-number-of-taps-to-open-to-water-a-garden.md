# LeetCode 1326 灌溉花园的最少水龙头数目

## 我的思路（50分钟）
- 前40分钟：先把水龙头转换成灌溉区间（超出边界的部分转为边界值），给区间排序；以为要用 DP 解，卡在状态转移很久，想的时候又参了点贪心进去，后面实在理不清直接重构，全部按贪心来
- 贪心：
  - 维护当前已到达的最右端 end
  - 遍历排序好的灌溉区间，用临时变量 tmp 保存当前 end 内可以到达的最远右端
  - 开一个小循环，灌溉区间左端 ≤ end 时更新 tmp 为这段区域的最大值，直到起始点 > end 退出
  - 退出时更新 end = tmp、计数加一，若退出时 tmp 没被更新，说明有断点无法覆盖整个花园，返回 -1
  - 全部区间跑完或 end 到达最右端时返回统计值
- 优化版：看提示把所有右端点按左端点桶排序，省去 sort
  - 每个桶只维护该左端点能到达的最远右端点
  - 维护搜索左边界 prev 和当前右边界 end
  - 循环：tmp 存当前 end，end 更新为 reach[prev:end+1] 的最大值，prev 更新到上一个搜索区间的右边界且计数加一
  - end 没更新说明有断点返回 -1，end 到达右边界退出返回计数

## 代码（桶优化版）
```python
class Solution:
    def minTaps(self, n: int, ranges: list[int]) -> int:
        reach = [0] * (n + 1)
        for i in range(n + 1):
            start = max(0, i - ranges[i])
            end = min(n, i + ranges[i])
            reach[start] = max(end, reach[start])   # 每个左端点只留最远右端

        prev = 0
        ans = 1
        end = reach[0]
        while end < n:
            tmp = end
            end = max(reach[prev:end + 1])          # 搜索区间内再跳一步
            if end == tmp:                          # 跳不动 = 断点
                return -1
            prev = tmp
            ans += 1
        return ans
```

## 关键
- reach 数组的语义：reach[s] = 从位置 s 出发一个水龙头能灌溉到的最右端
- 每轮循环 = 多开一个水龙头：在 [prev, end] 范围内找最远 reach 作为新 end

## 教训
- 看到"最少数量覆盖线段 [0, n]" → 贪心：reach 桶数组 + 跳数计数 + 断点检测；备选排序 + tmp 维护 end 内最远 reach
- 自己前40分钟的弯路：先想 DP 卡状态转移，又混进贪心理不清，"最少数量覆盖"本质就是区间调度贪心，DP 想不清时果断重构