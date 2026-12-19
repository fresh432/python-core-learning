# LeetCode 1653 使字符串平衡的最少删除次数（复习）

## 我的思路（2分钟）
- 记录当前遍历的 b 个数 cnt；每次遇到 a 做决策：ans = min(ans + 1, cnt)
- 选 ans + 1 表示删除当前的 a（分界点在该位置左边）；选 cnt 表示取消之前的所有删除、改为删除前面所有的 b（分界点在该位置右边）
- 遍历完的结果就是最少删除次数

## 代码
```python
class Solution:
    def minimumDeletions(self, s: str) -> int:
        cnt = 0
        ans = 0
        for ch in s:
            if ch == "b":
                cnt += 1
            else:
                ans = min(ans + 1, cnt)
        return ans
```

## 教训
- 复习： 2 分钟一遍过（30 → 2），"遇 b 统计、遇 a 决策"的计数法已熟悉