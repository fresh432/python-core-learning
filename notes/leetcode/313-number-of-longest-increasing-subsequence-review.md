# LeetCode 673 最长递增子序列的个数（复习）

## 我的思路（27分钟）
- 前7分钟：DP 法，cnt 作为计数数组，更新最长长度时 cnt 继承被拼接来源的个数；拼接结果与当前最长一样长则累加；更新 ans 时同理：先判断最长是否被更新（更新则 ans 初始化为当前个数），等长则把这条线路的个数累加到 ans
- 后20分钟：看二分解法
  - 用额外的 layer 数组，存"每种长度的子序列 → {结尾数字： 以该数字结尾的子序列个数}"的字典列表。
  - 二分更新 g 数组的同时按二分结果处理计数：插入位置在 g 数组之外说明要新开一层，初始化该数字的个数为"上一层中结尾数字小于它的子序列个数之和"；插入位置在 g 数组内，则在对应层添加该数字的个数（同样从上一层结尾小于它的个数之和得到），若当前层已有该数字的记录还要累加
  - 最后返回最后一层的个数之和

## 代码（DP 法）
```python
class Solution:
    def findNumberOfLIS(self, nums: list[int]) -> int:
        n = len(nums)
        dp = [1] * n
        cnt = [1] * n
        ans, max_len = 0, 0

        for i in range(n):
            for j in range(i):
                if nums[i] > nums[j]:
                    if dp[j] + 1 > dp[i]:     # 更长：继承个数
                        dp[i] = dp[j] + 1
                        cnt[i] = cnt[j]
                    elif dp[j] + 1 == dp[i]:  # 同长：累加个数
                        cnt[i] += cnt[j]
            if dp[i] == max_len:
                ans += cnt[i]
            elif dp[i] > max_len:
                max_len = dp[i]
                ans = cnt[i]
        return ans
```

## 代码（二分法）
```python
class Solution:
    def findNumberOfLIS(self, nums: list[int]) -> int:
        layer = []   # layer[r] = {结尾数字: 以该数字结尾、长度为 r+1 的子序列个数}
        g = []       # g[r] = 长度为 r+1 的递增子序列的最小尾部

        for num in nums:
            n = len(g)
            l, r = 0, n
            while l < r:                     # 第一个 >= num 的位置
                mid = (l + r) // 2
                if g[mid] < num:
                    l = mid + 1
                else:
                    r = mid

            if r == n:                       # 新层
                g.append(num)
                layer.append({})
                if len(layer) == 1:
                    layer[0][num] = 1
                else:
                    layer[-1][num] = sum(layer[-2][t] for t in layer[-2] if num > t)
            else:                            # 替换 g[r]，在 r 层记数
                g[r] = num
                if r == 0:
                    layer[0][num] = layer[0].get(num, 0) + 1
                else:
                    layer[r][num] = layer[r].get(num, 0) + sum(
                        layer[r - 1][t] for t in layer[r - 1] if num > t)

        return sum(layer[-1].values())
```

## 关键
- layer 数组是本题二分的核心：每层存"结尾数字 → 个数"的字典，替代 300 题单层只存一个"最优尾部"
- 计数来源：layer[r][num] = 上一层所有结尾 < num 的个数之和（+ 本层已有的 num 记录）

## 教训
- 复习 27 分钟（50 → 27），DP 法 7 分钟一遍过，上次标记的"二分法没看懂"这次通过看解析攻克
- 与 300 对比：300 的 g 每层只存一个最优尾部（信息够求长度），673 必须存每层所有结尾的计数（字典）