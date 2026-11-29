# LeetCode 60 排列序列

## 我的思路（35分钟）
- 前25分钟：回溯法：
  - 构建递归函数，外部维护全局计数 cnt 和全局答案 ans
  - 递归传入待选数组和当前路径。先判断是否全选完：选完则计数 +1，计数等于 k 时把路径数字组成字符串存入 ans 并返回 True
  - 正常构建路径是遍历待选数字，递归时传入截去已选数字后的数组，下层结束后 path.pop() 回溯。调试通过，但递归法耗时太多
- 看答案10分钟：数学法：
  - 选定一个位置 n 时，该位及后续位置产生的组合数等于 (n-1)!
  - 于是每次用 k 对当前位的组合数取整，得到当前位应填的数字（从待选数组弹出该数字），再用 k 对当前组合数取模用于下一次定位
  - 阶乘数组提前算好，遍历位置从高位到低位，定位 n 次即得第 k 个排列

## 代码（数学法）
```python
class Solution:
    def getPermutation(self, n: int, k: int) -> str:
        nums = [i + 1 for i in range(n)]
        fact = [1] * (n + 1)
        for j in range(2, n + 1):
            fact[j] = fact[j - 1] * j
        res = []
        k -= 1                          # 转成从 0 开始的序号
        for i in range(n, 0, -1):       # 从高位到低位
            f = fact[i - 1]             # 当前位每个数字占 (i-1)! 个排列
            idx = k // f                # 当前位选第 idx 个剩余数字
            k %= f
            res.append(str(nums.pop(idx)))
        return "".join(res)
```

## 教训
- 看到"第 k 个排列/组合" → 回溯枚举保底，但 n 大时必须用"阶乘进制"数学定位：k // fact[i-1] 定每一位
