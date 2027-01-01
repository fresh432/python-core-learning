# LeetCode 847 访问所有节点的最短路径（复习）

## 我的思路（16 分钟）
- 状态必须带上访问集合的 bitmask（可重复走，纯节点 BFS 会死循环），dist 是 [state][node] 二维，多源起点全部入队，state == target 直接返回步数。

## 代码
```python
class Solution:
    def shortestPathLength(self, graph: list[list[int]]) -> int:
        n = len(graph)
        total_states = 1 << n
        target = total_states - 1
        dist = [[inf] * (n) for _ in range(total_states)]
        q = deque()

        for i in range(n):
            state = 1 << i
            dist[state][i] = 0
            q.append((state, i))

        while q:
            state, node = q.popleft()
            step = dist[state][node]
            if state == target:
                return step
            for next_node in graph[node]:
                next_state = state | (1 << next_node)
                if dist[next_state][next_node] == inf:
                    dist[next_state][next_node] = step + 1
                    q.append((next_state, next_node))
```

## 教训
- 复习：4 分钟一遍过（50 → 16），"状态压缩 = 访问集合 + 当前节点"这个组合已熟悉
- 这题的 BFS 本质是"状态图上的最短路径"：把（访问集合， 当前节点）整体当一个状态，每个状态只访问一次，自然保证最短路。