# LeetCode 974 和可被 K 整除的子数组（复习）

## 我的思路（2分钟）
- 题意：找能被 k 整除的子窗口和的个数
- 前缀和只存余数：两个前缀和对 k 取模余数相同，则这两个前缀和组成的窗口元素总和能被 k 整除；每个匹配的前缀和都对应一个合法子窗口
- 每次前缀和累加后再对 k 取模，使前缀和始终为小于 k 的余数，可以用列表存余数，省空间省时间
- 非 Python 语言需先将前缀和加 k 再取模，避免负数

## 代码
```python
class Solution:
    def subarraysDivByK(self, nums: List[int], k: int) -> int:
        pre = [0] * k
        s, ans, pre[0] = 0, 0, 1
        for num in nums:
            s = (s + num) % k
            ans += pre[s]
            pre[s] += 1
        return ans
```

## 教训
- 复习: 2 分钟一遍过（30 → 2）， 同余计数（数组存余数 + 边加边取模）已掌握