# LeetCode 464 我能赢吗

## 我的思路（60分钟）
- 题意：判断是否存在"先手第一轮选某个数字后始终稳赢"的对策
- 前20分钟：想递归，每次传入可选数字和目标值，遍历可选数字判断是否能大于等于目标值（能则本轮玩家获胜），否则目标值减去该选择继续递归；但不知道怎么判断最后赢的是先手还是后手，卡住
- 看提示10分钟："对手必败时则我必胜"，也就是只要本轮玩家某一选择递归后，对手无论选什么都始终不能获胜，则本轮玩家获胜。从先手开始递归，第一轮某个选择能让下家始终不获胜则先手稳赢
- 花20分钟修改调试：主要在"下一轮玩家是否全部选择都不能获胜"的条件判断上调试；@cache 用字符串传递可选数字，处理花了不少时间，但最后还是通过了
- 最后又看答案10分钟：用位掩码标记数字是否已被选，维护一个位掩码，遍历时判断第 i 位是否已选（1 则跳过），未选则递归并把该位标记后传给下一层；优化掉之前大量的字符串操作

## 代码（位掩码版）
```python
from functools import cache

class Solution:
    def canIWin(self, maxChoosableInteger: int, desiredTotal: int) -> bool:
        if (maxChoosableInteger + 1) * maxChoosableInteger // 2 < desiredTotal:
            return False                          # 总和都不够，先手必败

        @cache
        def dfs(used, target):
            for i in range(1, maxChoosableInteger + 1):
                if used >> (i - 1) & 1:           # 数字 i 已被选
                    continue
                if i >= target or not dfs(used | (1 << (i - 1)), target - i):
                    return True                   # 直接达标，或对手必败
            return False                          # 所有选择都让对手能赢

        return dfs(0, desiredTotal)
```

## 关键
- 递归返回值语义："当前行动玩家是否能赢"，选 i 后若 i >= target 直接获胜；否则看对手在剩余状态下是否必败（not dfs(...)）
- 位掩码：used 的第 i-1 位标记数字 i 是否已选；状态是整数，@cache 友好
- 特判：1~n 总和 < desiredTotal 时先手永远凑不够，直接 False

## 教训
- 看到"轮流选数凑目标/能不能稳赢" → "对手必败则我必胜"递归 + 位掩码状态压缩
- 自己卡死的点：想区分"最后是先手赢还是后手赢"，实际递归只回答"当前行动方能否赢"，先手答案就是第一层调用，状态里不需要玩家身份
- 状态表示教训：字符串切片做记忆化状态又慢又占内存（3917ms/241MB → 位掩码 1913ms/196MB），集合类状态一律用位掩码整数
- 和 486 对比：486 区间两端取数（净得分差），464 任意数字选（剩余集合 + 目标值），博弈两兄弟：先判断取数方式，再定状态维度