# LeetCode 85 最大矩形（复习）

## 我的思路（15分钟）
- 用遍历上下边界压缩的方法：遍历上下边界，用数组保存当前上下边界内每一列的 1 的总数（高度数组）；找当前数组内"数字为当前高度"的最长子数组，用这个结果求面积并更新
- 通过了但时间复杂度很高；看了下答案说用单调栈，不过那个方法暂时还没看懂

## 代码
```python
class Solution:
    def maximalRectangle(self, matrix: list[list[str]]) -> int:
        n = len(matrix[0])
        heights = [0] * n
        ans = 0
        for row in matrix:
            for j in range(n):
                heights[j] = heights[j] + 1 if row[j] == "1" else 0
            for h in set(heights):          # 枚举高度，找 ≥h 的最长连续列段
                cur = 0
                for x in heights:
                    cur = cur + 1 if x >= h else 0
                    ans = max(ans, cur * h)
        return ans
```

## 教训
- 复习：15 分钟，第一次做的时间间隔太久，实际跟第一次做没什么区别了，但是单调栈的方法这次也还是没看懂