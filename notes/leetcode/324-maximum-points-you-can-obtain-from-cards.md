# LeetCode 1423 可获得的最大点数

## 我的思路（16分钟）
- 题意：只从数组头尾拿牌，恰好拿 k 张，使点数和最大
- 前13分钟：开始想到了之前的博弈类题目，后面想到可以转换成求定长滑动窗口的最小值，固定取 k 个，最后会留下 len − k 长的连续子数组；求拿走的最大和 = 找留下子数组的最小和。定长滑窗流程：最小和初始化为数组总和，窗口成型后更新最小和，弹出左边界过期值；最后用总和减去最小和即为最大点数
- 通过后又花3分钟看正向思维的解法：初始化 ans 为前 k 个点数和；i 从 1 遍历到 k，每次把当前选择中左边第 k−i 张（即所选序列的末尾）减去、加上数组倒数第 i 张，保留最大值

## 代码（反向：留最小和窗口）
```python
class Solution:
    def maxScore(self, cardPoints: List[int], k: int) -> int:
        n = len(cardPoints)
        m = n - k                     # 留下的连续段长度
        min_sum = total = sum(cardPoints)
        cnt = 0
        for i, p in enumerate(cardPoints):
            cnt += p
            if i - m >= 0:            # 弹出左边界过期值
                cnt -= cardPoints[i - m]
            if i >= m - 1:            # 窗口成型后更新
                min_sum = min(min_sum, cnt)
        return total - min_sum        # 拿走 = 总和 - 留下
```

## 代码（正向：逐步替换）
```python
class Solution:
    def maxScore(self, cardPoints: List[int], k: int) -> int:
        ans = cur = sum(cardPoints[:k])        # 初始全拿左边
        for i in range(1, k + 1):
            cur = cur + cardPoints[-i] - cardPoints[k - i]  # 左边换右边
            ans = max(ans, cur)
        return ans
```

## 教训
- 看到"从头尾取 k 个的最大和" → 反向转化（留下 n − k 定长窗口最小和）或正向枚举（前 k 个逐步右移替换）
- 和 1658 对比：1658 是"头尾拿凑 x 的最少次数"（留中间和 = sum − x 最长窗口），1423 是"头尾拿 k 个最大和"（留中间最小和窗口），同一"两端取"模型，一问次数（最长）一问最值（最小）

