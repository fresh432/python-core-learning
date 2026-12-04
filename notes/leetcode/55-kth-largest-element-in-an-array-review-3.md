# LeetCode 215 数组中的第 K 个最大元素（复习）

## 我的思路（14分钟）
- 题意：找排序后的第 k 大元素，第一时间想到堆排序，但这次还是打算尝试快速选择
- 快速选择：每次从数组中随机选一个数字作基准，将其余数字分为 big、small、equal 三部分；通过 k 落在哪个区间决定下一个递归方向；如果 k 落在 equal 数组中，说明第 k 大就是当前递归所选的随机数字
- 快速选择和二分答案的判定函数机制类似：都是通过判定看哪部分还有冗余来收敛边界

## 代码
```python
import random

class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        def dfs(nums, k):
            index = random.randint(0, len(nums) - 1)
            big, small, equal = [], [], []
            for num in nums:
                if num > nums[index]:
                    big.append(num)
                elif num < nums[index]:
                    small.append(num)
                else:
                    equal.append(num)
            if len(big) >= k:                    # 第 k 大在 big 中
                return dfs(big, k)
            elif k - len(big) <= len(equal):     # 第 k 大就是 pivot
                return nums[index]
            else:                                # 第 k 大在 small 中
                return dfs(small, k - len(big) - len(equal))
        return dfs(nums, k)
```

## 教训
- 复习： 14 分钟（23 → 14），这次主动选了上次薄弱的快速选择，三分支定位一遍通过
- 这次的类比值得记住：快速选择 = "按排名淘汰"，二分答案 = "按判定缩区间"，都是通过一次"判定"砍掉一半候选，思想同源