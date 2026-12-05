# LeetCode 4 寻找两个正序数组的中位数（复习）

## 我的思路（35分钟）
- 题意：找两个数组合并排序后的中位数。
- 两个数组分别有序，就在其中一个数组上切分，再用中位数的位置对另一个数组切分，每个数组被分成左右两部分
- 按中位数个数切分，切分点左侧数字是两数组总数的一半，两个切分点中必有一个是中位数；但拿中位数前需判断切分是否有效，通过判断切分点左边的数是否小于另一个数组切分点右边的数来移动切分点；切分点到位后才能取中位数；最后根据切分点落点和总数奇偶返回
- 前5分钟完成了二分查找部分，但后25分钟切分点边界处理有问题一直过不了；花5分钟看之前提交的代码改完通过，主要是最初决定切分点位置时选了一个在左半部分数组、一个在右半部分数组，处理麻烦；改成统一在数组右半部分后顺利通过

## 代码
```python
class Solution:
    def findMedianSortedArrays(self, nums1: list[int], nums2: list[int]) -> float:
        if len(nums2) < len(nums1):
            nums1, nums2 = nums2, nums1      # 在短数组上二分
        n, m = len(nums1), len(nums2)
        k = (n + m + 1) // 2                 # 左半部分应有 k 个数
        left, right = 0, n
        while left <= right:
            l = (left + right) // 2          # nums1 左半取 l 个
            r = k - l                        # nums2 左半取 r 个
            if l > 0 and nums1[l - 1] > nums2[r]:
                right = l - 1                # l 太大，左移
            elif l < n and nums1[l] < nums2[r - 1]:
                left = l + 1                 # l 太小，右移
            else:
                # 左半最大值
                if l == 0:
                    max_left = nums2[r - 1]
                elif r == 0:
                    max_left = nums1[l - 1]
                else:
                    max_left = max(nums1[l - 1], nums2[r - 1])

                if (m + n) % 2:
                    return max_left

                # 右半最小值
                if l == n:
                    min_right = nums2[r]
                elif r == m:
                    min_right = nums1[l]
                else:
                    min_right = min(nums1[l], nums2[r])

                return (max_left + min_right) / 2
```

## 关键
- 二分对象是"较短路数组的切分点 l"，另一个数组的切分点由 r = k - l 推出
- 有效性条件（左半全 ≤ 右半全）：nums1[l-1] ≤ nums2[r] 且 nums2[r-1] ≤ nums1[l]
- 四种越界边界：l==0、r==0（左半为空）、l==n、r==m（右半为空），分别只取另一边

## 教训
- 复习: 35 分钟：核心框架（二分 + 对侧切分）记得，但边界处理卡了 30 分钟
- 自己最初的"一左一右"切分点设计是自找麻烦：两侧语义不一致导致四种边界都要双份处理，对称的切分定义 = 一半的边界分支