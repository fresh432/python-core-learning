# LeetCode 1248 统计「优美子数组」（复习）

## 我的思路（2分钟）
- 滑动窗口构造 atMost(target)：求窗口中包含 ≤ target 个奇数的子窗口个数；atMost(k) − atMost(k−1) 即恰好 k 个奇数的子数组个数
- 函数内对奇数计数，计数超过 target 时收缩左边界；此时窗口中所有子窗口最多 k 个奇数，将窗口中所有点位作为左边界到当前右边界组成的窗口累计，即 res += r − l + 1，最后返回 ≤k 个奇数的子窗口总数

## 代码
```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        def atMost(target):
            res, cnt, l = 0, 0, 0
            for r, num in enumerate(nums):
                if num % 2:
                    cnt += 1
                while cnt > target:
                    cnt -= nums[l] % 2
                    l += 1
                res += r - l + 1
            return res
        return atMost(k) - atMost(k - 1)
```

## 教训
- 复习： 2 分钟一遍过（35 → 20 → 2），atMost 法已掌握