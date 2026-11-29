# LeetCode 423 从英文中重建数字

## 我的思路（26分钟）
- 找规律：看每个数字单词的特有字母。0 到 9 的偶数都有特有字母，z 只在 zero、w 只在 two、u 只在 four、x 只在 six、g 只在 eight，先按特有字母把偶数数出来
- 奇数用总字母数减去已确定数字消耗的部分：o 的总数 - zero - two - four = one 的个数；h - eight = three；f - four = five；s - six = seven；i - five - six - eight = nine
- 最后把各数字个数放到数组对应位置，列表推导式拼接返回

## 代码
```python
class Solution:
    def originalDigits(self, s: str) -> str:
        n0 = s.count("z")               # zero
        n2 = s.count("w")               # two
        n4 = s.count("u")               # four
        n6 = s.count("x")               # six
        n8 = s.count("g")               # eight
        n1 = s.count("o") - n0 - n2 - n4
        n3 = s.count("h") - n8
        n5 = s.count("f") - n4
        n7 = s.count("s") - n6
        n9 = s.count("i") - n5 - n6 - n8
        n = [n0, n1, n2, n3, n4, n5, n6, n7, n8, n9]
        ns = [str(num) * cnt for num, cnt in enumerate(n)]
        return "".join(ns)
```

## 关键
- 这类"消元序"要按依赖排好：偶数是零依赖直接数，奇数依赖偶数的结果，先消零依赖，再逐级消元

## 教训
- 看到"字母混合求各数字出现次数" → 找"唯一标识字母"（偶数先行），其余用减法消元
