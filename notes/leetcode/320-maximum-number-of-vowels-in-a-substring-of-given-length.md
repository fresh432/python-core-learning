# LeetCode 1456 定长子串中元音的最大数目

## 我的思路（5分钟）
- 题意：找长度为 k 的窗口内元音字母的最大个数
- 滑动窗口：维护元音计数，记录每次移动窗口时进来的元音和出去的元音，每次移动更新当前窗口的最大值

## 代码
```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        ans = 0
        cnt = 0
        m = {"a", "e", "i", "o", "u"}
        for i, ch in enumerate(s):
            if ch in m:
                cnt += 1
            if i >= k and s[i - k] in m:   # 窗口左边界离开
                cnt -= 1
            ans = max(ans, cnt)
        return ans
```

## 教训
- 定长窗口计数的裸题，"进加出减"三行框架