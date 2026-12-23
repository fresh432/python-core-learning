# LeetCode 1074 元素和为目标值的子矩阵个数（复习）

## 我的思路（14分钟）
- 题意：找子矩阵和为目标值的个数。
- 如果一个一个子矩阵遍历会很慢而且复杂，所以把矩阵进行压缩
  - 把连续行的元素值压缩到一维数组中，再利用 560 题的哈希前缀求和方法，就能找到当前上下界内能匹配的子矩阵个数
  - 把所有上下界组合都压缩一遍后累加，就是完整矩阵中和为目标值的子矩阵个数

## 代码
```python
class Solution:
    def numSubmatrixSumTarget(self, matrix: list[list[int]], target: int) -> int:
        def subSum(nums, k):             # 560 模板
            cnt = defaultdict(int)
            s = 0
            ans = 0
            for num in nums:
                cnt[s] += 1              # 先记录之前的前缀和
                s += num
                ans += cnt[s - k]
            return ans

        n = len(matrix)
        m = len(matrix[0])
        ans = 0
        for i in range(n):               # 枚举上边界
            prev = [0] * m
            for j in range(i, n):        # 扩展下边界
                for index, num in enumerate(matrix[j]):
                    prev[index] += num   # 行压缩成列和数组
                ans += subSum(prev, target)
        return ans
```

## 教训
- 复习：14 分钟（50 → 14），"枚举上下边界 + 压缩 + 560 模板"已清晰

