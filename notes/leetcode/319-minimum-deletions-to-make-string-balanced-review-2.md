# LeetCode 1653 使字符串平衡的最少删除次数（复习）

## 我的思路（1分钟）
- 遍历字符串：碰到 b 就计数；碰到 a 就决策，如果仅删除当前 a 可以使 ans 更小，就只对 ans 加一；如果删除当前 a 后操作总数已经大于当前 a 前面所有 b 的数量，那就撤回之前所有删除、改为删除当前 a 前面所有的 b
- 删 a 和不删 a 分别表示分界线在当前 a 的左边和右边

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
- 复习：1 分钟（30 → 2 → 1），转移方程的语义独立重新推导出来了