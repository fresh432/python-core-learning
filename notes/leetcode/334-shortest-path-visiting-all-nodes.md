# LeetCode 847 访问所有节点的最短路径

## 我的思路（50分钟）
- 前25分钟看不出丝毫头绪：想从某一个点出发深度优先，但因为可以走回头路，普通标记数组不好用
- 看答案25分钟：所有点一起出发（多源 BFS），用二维状态保存遍历到某节点时的步数，一个维度是访问过的节点集合、另一个维度是当前访问的节点；访问集合用二进制表示压缩空间
- 每个节点都作为出发节点（初始 state = 1 << i）；按遍历的节点更新已访问节点的二进制码，更新当前状态的最短路径；因为最后要求连通所有节点的最短路径，当二进制码达到 2^n − 1 时说明所有节点都走过了，直接返回当前状态的最短路径

## 代码
```python
class Solution:
    def shortestPathLength(self, graph: list[list[int]]) -> int:
        n = len(graph)
        total_states = 1 << n
        target = total_states - 1      # 全 1：所有节点都访问过

        dist = [[inf] * n for _ in range(total_states)]
        q = deque()
        for i in range(n):             # 多源起点：每个点单独出发
            start_state = 1 << i
            dist[start_state][i] = 0
            q.append((start_state, i))

        while q:
            state, u = q.popleft()
            step = dist[state][u]
            if state == target:
                return step
            for v in graph[u]:
                next_state = state | (1 << v)   # 更新访问集合
                if dist[next_state][v] == inf:  # BFS 首次到达即最短
                    dist[next_state][v] = step + 1
                    q.append((next_state, v))
        return -1
```

## 关键
- 状态 = （访问集合 bitmask, 当前节点）：同一节点在不同访问集合下是不同的状态，走回头路天然合法
- dist 用 inf 判重 = BFS 按层扩展的天然去重

## 教训
- 看到"访问所有节点的最短路径（可重复走）" → 状态压缩 BFS：bitmask 集合 + 当前点，多源起点，全集返回
- 自己前25分钟的卡点：DFS + 普通标记处理不了回头路，"可重复走"意味着状态必须包含访问集合