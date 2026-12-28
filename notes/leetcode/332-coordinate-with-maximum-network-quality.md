# LeetCode 1620 网络信号最好的坐标
- 我的思路（20分钟）
- 前15分钟只想到了暴力穷举，实在想不出怎么直接定位到最优点附近
- 看了下坐标范围和塔的个数范围都是 50，花5分钟试枚举：
  - 从左到右、从下到上依次枚举（这样正好符合字典序）
  - 计算每个点到所有塔之间的距离，通过 radius 跳过范围外的塔，把能传到的塔的信号累加得到当前坐标的信号
  - 比较并维护最大信号坐标进行更新。通过，答案也说这题除了一点剪枝优化外没什么特别的

## 代码
```python
class Solution:
    def bestCoordinate(self, towers: list[list[int]], radius: int) -> list[int]:
        def sum_q(i, j, r):
            res = 0
            for t in towers:
                d = ((t[0] - i) ** 2 + (t[1] - j) ** 2) ** (1 / 2)
                if d > r:
                    continue
                res += t[2] // (1 + d)
            return res

        ans = ((0, 0), 0)
        for i in range(51):              # 按 (i, j) 字典序枚举
            for j in range(51):
                cur_q = sum_q(i, j, radius)
                if cur_q > ans[1]:       # 严格大于才更新 → 保证字典序最小
                    ans = ((i, j), cur_q)
        return ans[0]
```

## 关键
- 枚举顺序天然满足字典序：只在信号严格更大时更新坐标，相等时保留先遇到的（即字典序更小的）

## 教训
- 看到"网格上信号最优点" → 先看数据范围再选算法：坐标 0~50、塔数 ≤50，O(51² × n) 暴力就是正解
- 自己前15分钟想找"直接定位"的聪明方法是弯路，范围小（≤50）时暴力枚举优先，不要过度设计