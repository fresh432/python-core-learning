# LeetCode 904 水果成篮

## 我的思路（21分钟）
- 题意：只能装两种水果，遇到的每棵树都必须装，遇到第三种水果后后续不能装，看成滑动窗口：窗口内最多只能有两种水果；采摘起点是窗口左边界，第三种水果出现处是采摘右边界；统计最大窗口长度返回
- 水果种类数不固定，用哈希表维护窗口内每种水果的出现个数：从头遍历果树，当前水果计数 +1；若当前水果种类超过两种，收缩左边界（弹出水果计数减一）直到窗口恢复到 2 种；更新最大窗口大小

## 代码
```python
class Solution:
    def totalFruit(self, fruits: list[int]) -> int:
        cnt = defaultdict(int)
        ans = 0
        j = 0
        for i, f in enumerate(fruits):
            cnt[f] += 1
            while len(cnt) > 2:
                cnt[fruits[j]] -= 1
                if cnt[fruits[j]] == 0:
                    del cnt[fruits[j]]   # 种类消失才从哈希表删除
                j += 1
            ans = max(ans, i - j + 1)
        return ans
```

## 教训
- 看到"至多两种元素的最长子数组" → 滑窗 + 哈希计数
- 与 1004 对比：1004 是 0/1 数组（固定两种值）；904 种类数不固定，种类固定用计数器，种类不固定用哈希表，判断条件是 len(cnt) > 2