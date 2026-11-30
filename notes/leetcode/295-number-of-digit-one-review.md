# LeetCode 233 数字 1 的个数（复习）

## 我的思路（21分钟）
- 从低位到高位计算每个位出现 1 的次数，每位次数由当前位数字和其高位与低位决定，按当前位 cur 分三种情况
  - cur == 0：当前位出现 1 的次数仅由高位决定，高位每增 1 说明当前位出现过 10^digit 次 1，即 high × digit
  - cur == 1：还要单独记一次 1，且加上低位数值，该位为 1 时低位的所有情况该位都是 1，即 high × digit + low + 1
  - cur > 1：当前位为 1 时的后缀全部统计，即 (high + 1) × digit
- 最后将所有位的 1 累加。每位独立算等价于把问题转换成"选定该位为 1 时求其他数字的取值组合总数"，按当前位置的值划分组合边界

## 代码
```python
class Solution:
    def countDigitOne(self, n: int) -> int:
        ans = 0
        digit = 1
        high, cur, low = n // 10, n % 10, 0
        while cur != 0 or high != 0:
            if cur == 0:
                ans += high * digit
            elif cur == 1:
                ans += high * digit + low + 1
            elif cur > 1:
                ans += (high + 1) * digit
            low += cur * digit
            digit *= 10
            cur = high % 10
            high //= 10
        return ans
```

## 教训
复习： 21 分钟（50 → 21），按位统计三分类暂已掌握，且这次能讲清"组合边界"的语义，cur 的值决定"1 的后缀能否取满整段 digit 区间"
