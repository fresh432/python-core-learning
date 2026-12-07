# LeetCode 1052 爱生气的书店老板

## 我的思路（19分钟）
- 题意：找到最高效使用"秘密技巧"（固定 minutes 窗口的老板不生气）后的最大满意顾客数。窗口固定，滑动窗口解决
- 先统计原本就满意的顾客总数 total（grumpy[i] == 0 的顾客累加）
- 遍历每分钟：grumpy[index] == 1 的顾客进入当前窗口，把该组加进 total（技巧转化）；当 index - minutes >= 0 且离开窗口的顾客组原本不满意时，从 total 减去
- 遍历中始终用 ans 维护 total 的最大值，返回 ans

## 代码
```python
class Solution:
    def maxSatisfied(self, customers: List[int], grumpy: List[int], minutes: int) -> int:
        n = len(grumpy)
        total = 0
        for i in range(n):                    # 原本就满意的基线
            if grumpy[i] == 0:
                total += customers[i]
        ans = total
        for index, num in enumerate(customers):
            if grumpy[index] == 1:            # 不满意组进入窗口
                total += customers[index]
            if index - minutes >= 0 and grumpy[index - minutes] == 1:  # 离开窗口
                total -= customers[index - minutes]
            ans = max(ans, total)
        return ans
```

## 关键
- 单循环同时完成"初始窗口构建"和"窗口滑动"：index < minutes 时只加不减（窗口未满），index >= minutes 时进出同步维护
- 只有 grumpy == 1 的顾客组影响 total，满意组进出窗口不改变总数

## 教训
- 看到"固定窗口激活、窗口内状态翻转" → 基线 + 窗口内增量的滑动窗口
- 与 1004 对比：1004 窗口约束 0 的个数（最长窗口），1052 窗口贡献可加可减的增量（最大基线+增量），窗口是"约束"还是"增量来源"，决定维护的对象