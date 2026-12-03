# LeetCode 464 我能赢吗（复习）

## 我的思路（7分钟）
- 题意：判断是否存在先手玩家选择某一数字之后能够稳赢的情况，某选项稳赢，代表该情况下对手的所有选择到最后都赢不了
- 构建递归函数：每层对当前所有可选数字遍历，选择某数字后将剩余可选数字和被削减后的目标值传入下一轮递归；下一轮递归结果就是对手的所有选择，只要下一轮中对手所有选择都导致输局，这轮该选择就是稳赢选择，游戏即存在先手稳赢
- 优化点：传递剩余可选数字时用位掩码代替字符串，判断是否存在用 used >> i & 1，选中后用 used | 1 << i 传递；省去大部分字符串切片和转换操作，@cache 也更省空间

## 代码（位掩码版）
```python
from functools import cache

class Solution:
    def canIWin(self, maxChoosableInteger: int, desiredTotal: int) -> bool:
        if (maxChoosableInteger + 1) * maxChoosableInteger // 2 < desiredTotal:
            return False

        @cache
        def dfs(used, target):
            for i in range(1, maxChoosableInteger + 1):
                if used >> (i - 1) & 1:
                    continue
                if i >= target or not dfs(used | (1 << (i - 1)), target - i):
                    return True
            return False

        return dfs(0, desiredTotal)
```

## 教训
- 复习： 7 分钟一遍过（60 → 7），"对手必败则我必胜" + 位掩码已熟悉
- 这次的总结更凝练：递归返回值 = "当前行动方能否赢"，对手的败局就是我的胜局，博弈递归只需一个布尔语义