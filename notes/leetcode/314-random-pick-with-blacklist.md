# LeetCode 710 黑名单中的随机数

## 我的思路（40分钟）
- 题意：保证返回的随机数不在黑名单内，且黑名单外每个数概率相同
- 前18分钟：白名单映射，黑名单外的数放进白名单数组，随机取白名单下标。空间超限；纯拒绝采样超时；折中"n 远大于黑名单用拒绝采样、否则白名单"，通过但时间开销大
- 看提示：先算白名单长度 w = n - len(blacklist)，把 [0, w) 内的黑名单元素映射到 [w, n) 内的白名单数；在 [0, w) 内直接随机采样，碰到黑名单数就找映射值。只调用一次随机数，空间 ≤ 黑名单大小。花22分钟实现

## 代码（映射法）
```python
class Solution:
    def __init__(self, n: int, blacklist: List[int]):
        self.blacklist = set(blacklist)
        self.w = n - len(blacklist)          # 白名单长度 = 采样区间
        j = self.w
        self.hash_map = {}
        for i in self.blacklist:
            if i < self.w:                   # 只处理落在采样区内的黑名单
                while j < n and j in self.blacklist:
                    j += 1                   # 找到 [w, n) 内的白名单数
                self.hash_map[i] = j
                j += 1

    def pick(self) -> int:
        num = random.randint(0, self.w - 1)
        return num if num not in self.blacklist else self.hash_map[num]
```

## 关键
- 核心思想：把采样区间压缩到 [0, w)，区间内的黑名单元素"借用"区间外的白名单身份（映射表），区间外白名单被映射后不再参与采样
- 初始化时一次完成映射；pick 是 O(1) 一次随机

## 教训
- 看到"等概率随机排除黑名单" → 压缩映射（w = n - |blacklist|，区间内黑名单映射区间外白名单）
- 自己两版方案（白名单数组、混合拒绝采样）各自的死穴：白名单数组空间 O(n)、拒绝采样期望调用次数不可控，映射法是空间 O(|blacklist|) 时间 O(1) 的最优点