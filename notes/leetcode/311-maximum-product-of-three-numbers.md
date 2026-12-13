# LeetCode 628 三个数的最大乘积

## 我的思路（6分钟）
- 开始想的是用堆维护前三个最大的数字再返回乘积，不通过，因为两个最小负数的乘积可能更大，而且用堆来排序想复杂了
- 改成直接 sort 排序，返回 max（两个最小值 × 最大值， 三个最大值）

## 代码
```python
class Solution:
    def maximumProduct(self, nums: list[int]) -> int:
        nums.sort()
        return max(nums[0] * nums[1] * nums[-1],
                   nums[-1] * nums[-2] * nums[-3])
```

## 教训
- 看到"三个数最大乘积" → 排序后比较"两大负×最大"与"三大正"
- 踩坑提醒：乘积类问题先想负数，最大乘积可能来自两个最小负数；sort 一行解决的事不要上堆
