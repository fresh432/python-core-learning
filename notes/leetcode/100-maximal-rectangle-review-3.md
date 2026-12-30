# LeetCode 85 最大矩形（复习）

## 我的思路（20分钟）
- 从上到下遍历拿到以每一层为底的柱高数组；单调栈存递增柱下标
- 遇到更矮的柱子就把栈顶高柱弹出，以弹出柱为高、弹出后栈顶下标与当前柱下标间的距离为宽，计算并更新最大面积
- 最后利用事先添加在柱数组尾部的 0 高柱对栈中剩余柱进行清算
- 因为想尝试把单调栈的栈底哨兵和柱数组尾部的清算哨兵共用处理，花了点时间调试才通过

## 代码
```python
class Solution:
    def maximalRectangle(self, matrix: list[list[str]]) -> int:
        m, n = len(matrix), len(matrix[0])
        h = [0] * (n + 1)            # 尾部多一个 0，兼作清算哨兵
        ans = 0
        for i in range(m):
            s = [-1]                 # 栈底哨兵
            for j in range(n + 1):
                if j == n or matrix[i][j] == "0":
                    h[j] = 0
                else:
                    h[j] += 1
                while h[s[-1]] > h[j]:
                    height = h[s.pop()]
                    width = j - s[-1] - 1
                    ans = max(ans, height * width)
                s.append(j)
        return ans
```

## 教训
- 复习：20 分钟（45 → 20），结算公式已零错误