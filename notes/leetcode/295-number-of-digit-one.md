# LeetCode 233 数字 1 的个数

## 我的思路（50分钟）
- 前40分钟：想到的规律是"当数字的高位到达第 i 位时，当前位能实现的数字中至少有 i×10^(i-1) 个 1"，想从高位开始算 1 的个数一直算到低位，但实现太绕始终写不出来
- 看答案10分钟：思路是单独算每一位上 1 出现的次数，当前位为第 i 位时，该位出现 1 的次数由高位和低位共同决定：当前位为 0 时只看高位（high × digit）；当前位为 1 时还要加上低位部分（high × digit + low + 1）；当前位大于 1 时直接 (high + 1) × digit。逐位累加所有位

## 代码
```python
class Solution:
    def countDigitOne(self, n: int) -> int:
        digit, res = 1, 0
        high, cur, low = n // 10, n % 10, 0
        while high != 0 or cur != 0:
            if cur == 0:
                res += high * digit
            elif cur == 1:
                res += high * digit + low + 1
            else:
                res += (high + 1) * digit
            # 整体右移一位：低位纳入 cur 的旧值，cur 取 high 的个位
            low += cur * digit
            cur = high % 10
            high //= 10
            digit *= 10
        return res
```

## 关键
- 按位拆解：n 的每一位上 1 的贡献只与"高位 high、当前位 cur、低位 low"三元组有关
- 三种情况：cur = 0 → high × digit；cur = 1 → high × digit + low + 1；cur > 1 → (high + 1) × digit
- 迭代更新：low 累加旧 cur、cur 取 high 个位、high 整除 10、digit 乘 10

## 教训
- 看到"统计 1~n 中某数字出现次数" → 按位统计模板（cur 三分类），不要想"整段规律"