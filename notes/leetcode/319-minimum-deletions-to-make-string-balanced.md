# LeetCode 1653 使字符串平衡的最少删除次数

## 我的思路（30分钟）
- 题意：用最少删除次数使字符串中 a 全在左边、b 全在右边
- 前25分钟：
  - 先统计字符，维护"出现过的 b 个数"字段
  - 遍历字符串，遇 b 计数加一
  - 以当前下标为分界点（分界点左边全 a、右边全 b），用"边界左边的 b + 边界右边的 a"之和更新最小删除次数。
  - 因为分界点取在当前下标的右侧，会漏掉"下标 0 左侧分界"的情况，所以 ans 初始化为字符串中 a 的个数（在 0 左侧分界时需删掉所有 a）。 通过但感觉不够快
- 看答案5分钟：更简洁的"类 DP"计数法
  - 只需维护 ans（最小删除数）和 cnt（当前遍历下标左边的 b 个数）
  - 遍历字符串：遇 b 只统计不决策；遇 a 做决策 ans = min(ans + 1, cnt)，左边表示只删当前这个 a（分界点在 a 的左边），右边表示删掉左边所有的 b（分界点在 a 的右边），取更小的更新

## 代码（枚举分界点法）
```python
from collections import Counter

class Solution:
    def minimumDeletions(self, s: str) -> int:
        cnt = Counter(s)
        see_b = 0
        c_b = cnt["b"]           # 分界点右侧还剩的 b 数
        n = len(s)
        ans = cnt["a"]           # 补漏：分界点在 0 左侧时需删全部 a
        for i, ch in enumerate(s):
            if ch == "b":
                see_b += 1
                c_b -= 1
                ans = min(ans, n - (i + 1) - c_b + see_b)  # 左 b + 右 a
        return ans
```

## 代码（计数法）
```python
class Solution:
    def minimumDeletions(self, s: str) -> int:
        cnt = 0                 # 当前下标左边 b 的个数
        ans = 0
        for ch in s:
            if ch == "b":
                cnt += 1        # b 在左边无代价，只统计
            else:
                ans = min(ans + 1, cnt)   # 删这个 a 或 删左边所有 b
        return ans
```

## 关键
- 计数法的决策只在遇到 a 时发生：分界点在 a 左边（删 a，代价 ans+1）或右边（删左边所有 b，代价 cnt），分界点这个概念被隐式消掉
- 遇 b 永不决策：b 出现在左边没有代价，分界点可以无成本右移

## 教训
- 看到"最少删除使字符串满足 a…ab…b 形态" → 计数法：遇 a 决策 min(ans+1, cnt)，遇 b 只统计