# LeetCode 440 字典序的第 K 小数字

## 我的思路（40分钟）
- 前30分钟：一头雾水，写不出来
- 看答案10分钟：前缀计数法：
  - 构建类似十叉树的结构，每个数有 0~9 十个分支
  - 让指针 p 从第 p 小的数开始算前缀和：如果以当前数为前缀的数字总数超过 k 个，说明目标在当前前缀的子树中，进入子树（前缀 ×10，p 前进一步）；如果还没到 k 个，说明该子树可整体放弃，直接找下一棵（p 前进当前前缀下的数字个数，前缀 +1）
- 计数函数：先把左右边界初始化为 prefix 与 prefix + 1，每层计完数后左右边界同乘 10 进入下一层；当前层右边界超过 n 时计入"左边界到 n"的个数，否则计入两端差值，最后返回总数

## 代码
```python
class Solution:
    def findKthNumber(self, n: int, k: int) -> int:
        def count(prefix):
            cnt = 0
            cur, nxt = prefix, prefix + 1
            while cur <= n:
                cnt += min(nxt, n + 1) - cur   # 当前层区间长度（截断到 n）
                cur *= 10
                nxt *= 10
            return cnt

        p = 1
        prefix = 1
        while p < k:
            cnt = count(prefix)
            if p + cnt > k:       # 目标在该前缀的子树内
                prefix *= 10
                p += 1            # 进入第一个孩子
            else:                 # 整棵子树跳过
                prefix += 1
                p += cnt          # 前进整个前缀的计数
        return prefix
```

## 关键
- 把 1~n 看成一个"字典序十叉树"，找第 k 小 = 在树上按计数走 k 步
- count(prefix)：统计以 prefix 为前缀的数字在 1~n 中有多少个（逐层区间求和，右端截断 n+1）
- 决策：p + cnt > k → 目标在子树内，下沉（×10）；否则跳过整棵子树（+1，p += cnt）

## 教训
- 看到"字典序第 K 小/数字前缀统计" → 十叉树前缀计数 + 指针走步