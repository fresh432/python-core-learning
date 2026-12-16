# LeetCode 1673 找出最具竞争力的子序列

## 我的思路（30分钟）
- 题意：找长度为 k 的、整体数字最小的子序列（字典序最小，且子序列保持原相对顺序）
- 单调栈：当前选中的数字小于栈顶元素时弹栈，直到栈空或栈顶小于当前元素
- 为保证子序列长度为 k：剩余待遍历元素不足以在弹栈后凑成 k 长子序列时停止弹栈，用弹出预算 cnt = len(nums) − k 控制，每次弹栈消耗一个预算
- 当前元素入栈，最后返回栈中前 k 个元素的切片

## 代码
```python
class Solution:
    def mostCompetitive(self, nums: List[int], k: int) -> List[int]:
        stack = []
        cnt = len(nums) - k              # 弹出预算：最多可丢弃的元素数

        for num in nums:
            while stack and cnt > 0 and stack[-1] > num:
                stack.pop()
                cnt -= 1                 # 花掉一个"丢弃名额"
            stack.append(num)
        return stack[:k]                 # 栈可能超过 k，截断
```

## 关键
- 弹出三要素：比较条件（栈顶 > 当前）、弹出预算（cnt > 0）、长度保障（预算即"还能丢几个"）
- cnt = n − k 的语义：总共要丢 n − k 个元素，每弹一次花一个名额，花完就不能再弹，保证剩下的元素足够凑满 k

## 教训
- 看到"长度为 k 的字典序最小子序列" → 单调栈 + 弹出预算 cnt = n − k
- 和 316 对比：316"去除重复字母"弹出条件是"栈顶后续仍存在"（cnt 数组），1673 弹出条件是"还有预算"（cnt 计数）