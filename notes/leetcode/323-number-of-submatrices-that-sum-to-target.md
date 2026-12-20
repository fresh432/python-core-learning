# LeetCode 1074 元素和为目标值的子矩阵个数

## 我的思路（50分钟）
- 前40分钟：想先求二维矩阵的前缀和，再通过四个角计算子矩阵中和为目标值的个数，感觉太复杂写不出来
- 看答案10分钟：把题目转换成 560 题，二维压缩成一维，枚举上下边界，把边界内的元素按列压缩成行数组，再用行数组跑 560 的"子数组和为目标值的个数"，累加所有边界的满足个数

## 代码
```python
class Solution:
    def numSubmatrixSumTarget(self, matrix: list[list[int]], target: int) -> int:
        def subarraySum(nums, k):        # 560 模板
            ans = s = 0
            cnt = defaultdict(int)
            for num in nums:
                cnt[s] += 1              # 先记录"之前的前缀和"
                s += num
                ans += cnt[s - k]
            return ans

        n = len(matrix[0])
        ans = 0
        for i in range(len(matrix)):     # 枚举上边界
            col_sum = [0] * n
            for row in matrix[i:]:       # 向下扩展下边界
                for j, num in enumerate(row):
                    col_sum[j] += num    # 列和压缩成一维
                ans += subarraySum(col_sum, target)
        return ans
```

## 教训
- 看到"子矩阵和为目标值" → 枚举上下边界降维成一维，套 560 前缀和+哈希模板
- 自己前 40 分钟想"二维前缀和 + 四个角"走不通，矩阵子区域计数题的标准手法就是"枚举一对边界 + 压缩 + 一维模板"
- 与 560 对比：560 是一维裸题，1074 是"二维转一维后套 560"，降维是矩阵前缀和题的通用钥匙
