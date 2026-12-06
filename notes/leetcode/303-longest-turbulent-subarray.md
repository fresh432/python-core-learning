# LeetCode 978 最长湍流子数组

## 我的思路（30分钟）
- 题意：找最长连续波浪状（湍流）子数组
- 前25分钟：想过 DP（像最长回文子串或戳气球的窗口 DP），想不出状态转移公式；改用滑动窗口，用 flag 标记当前要找上升还是下降的数字，每次判断当前数字能否波浪传递，不能则收缩窗口并重新初始化 flag 和计数 cnt，每遍历一个数字更新最长记录并右扩窗口，最后返回最长记录
- 通过后又花5分钟看答案的 DP 法：DP法更简单，只需要up 和 down 两个状态数组，up[i] 依赖 down[i-1]、down[i] 依赖 up[i-1]；初始化都为 1，从下标 1 开始遍历；当前数字大于前一个时更新 up[i] = down[i-1] + 1，小于时 down[i] = up[i-1] + 1；全局 ans 维护最长湍流数组返回

## 代码（DP 版）
```python
class Solution:
    def maxTurbulenceSize(self, arr: List[int]) -> int:
        n = len(arr)
        up = [1] * n
        down = [1] * n
        ans = 1
        for i in range(1, n):
            if arr[i] > arr[i - 1]:        # 上升段接前面的下降段
                up[i] = down[i - 1] + 1
            elif arr[i] < arr[i - 1]:      # 下降段接前面的上升段
                down[i] = up[i - 1] + 1
            ans = max(ans, up[i], down[i])
        return ans
```

## 教训
- 看到"波浪/交替升降的最长子数组" → up/down 双状态 DP：两个状态互相依赖，交替接力
- 自己先写滑动窗口（25 分钟）再发现 DP 更简单，"相邻关系决定状态"的题，双状态 DP 往往比窗口维护 flag 干净（flag 版初始化 cnt/flag 的边界很绕）
