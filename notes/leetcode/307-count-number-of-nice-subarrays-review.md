# LeetCode 1248 统计「优美子数组」（复习）

## 我的思路（20分钟）
- 前15分钟：atMost 法，求"最多 k 个"和"最多 k-1 个"奇数的窗口个数，二者之差就是恰好 k 个的个数。具体实现没想出来，看解析才懂：求最多 k 个时，用滑动窗口维护窗口中奇数始终 ≤ k 个，每次统计窗口长度，窗口长度实际指"从窗口中任选一个起点到当前右边界组成的子窗口的个数"，这些子窗口的奇数个数都 ≤ k；累加所有窗口长度即"≤k 个奇数的所有子窗口个数"，再减去 ≤k-1 个的结果即恰好 k 个
- 后5分钟：队列法重写，队列存奇数下标，右边界前进时，左边界到上一个淘汰掉的奇数下标之间的所有位置都能与当前右边界组成一个含 k 个奇数的子窗口；奇数超 k 时更新 prev = 队首弹出下标
- 两法对比：atMost 法更通用（可推广到任意"恰好 k"的窗口计数题），队列法只适用于"特定离散数字的个数"这类可记录下标的场景，换成"乘积为 k"就不能用了

## 代码（atMost 法）
```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        def atMost(target):              # ≤ target 个奇数的子窗口总数
            cnt, res, l = 0, 0, 0
            for r, num in enumerate(nums):
                cnt += num % 2
                while cnt > target:      # 奇数超量，收缩左边界
                    cnt -= nums[l] % 2
                    l += 1
                res += r - l + 1         # 以 r 结尾、奇数 ≤ target 的子窗口个数
            return res
        return atMost(k) - atMost(k - 1) # 恰好 k 个 = ≤k 减去 ≤k-1
```

## 代码（队列法）
```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        ans, queue = 0, deque()
        prev = 0
        for i, num in enumerate(nums):
            if num % 2:
                queue.append(i)          # 奇数下标入队
            if len(queue) > k:
                prev = queue.popleft() + 1
            if len(queue) == k:
                ans += queue[0] - prev + 1
        return ans
```

## 教训
- 复习： 20 分钟（35 → 20），atMost 法这个"恰好 k = 至多 k − 至多 k-1"是"恰好 k"类问题的通用解法，比队列法适用面更广（队列法依赖"离散可下标化"的条件）
- 记住 res += r - l + 1 的含义：每个右端点贡献"窗口长度"个合法子数组