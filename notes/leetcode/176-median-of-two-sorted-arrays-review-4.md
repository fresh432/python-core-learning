# LeetCode 4 寻找两个正序数组的中位数（复习）

## 我的思路（20分钟）
- 二分查找切分：将两个数组按中位数位置切分成左右两边，切分点统一放数组右半部分可统一边界判断
- 左边数字全都比右边小时，中位数就是两个切分点中的其中一个。
- 具体实现：
  - 先选较短数组二分，用中位数位置 k 减去短数组切分点 l 得到长数组切分点 r
  - 当短数组和长数组的切分点都满足"左边数字小于右边数字"时找到中位数，否则收敛边界
- 边界判断：
  - 短数组切分点在 0 → 中位数在长数组切分点位置
  - 长数组切分点在 0 → 中位数在短数组切分点
  - 都不是则取两个切分点左边数字的最大值（因为切分点左边的数都小于右边的数）。总长度为奇数时到这里直接返回
  - 偶数还要找右边最小值，同样先判断切分点是否在 m 或 n 边界上，在就取另一个数组切分点的数，都不在取最小值，最后 （左最大 + 右最小） / 2 返回

## 代码
```python
class Solution:
    def findMedianSortedArrays(self, nums1: list[int], nums2: list[int]) -> float:
        if len(nums1) > len(nums2):
            nums1, nums2 = nums2, nums1   # 在短数组上二分
        m, n = len(nums1), len(nums2)
        i, j = 0, m
        k = (m + n + 1) // 2
        while i <= j:
            l = (i + j) // 2
            r = k - l
            if l < m and nums1[l] < nums2[r - 1]:
                i = l + 1                 # l 太小
            elif l > 0 and nums2[r] < nums1[l - 1]:
                j = l                     # l 太大
            else:
                # 左半最大值（四种边界）
                if l == 0:
                    max_left = nums2[r - 1]
                elif r == 0:
                    max_left = nums1[l - 1]
                else:
                    max_left = max(nums1[l - 1], nums2[r - 1])
                if (m + n) % 2:
                    return max_left
                # 右半最小值（四种边界）
                if l == m:
                    min_right = nums2[r]
                elif r == n:
                    min_right = nums1[l]
                else:
                    min_right = min(nums1[l], nums2[r])
                return (max_left + min_right) / 2
```

## 教训
- 复习： 20 分钟（上次 35 → 20），这次一次通过没有卡边界