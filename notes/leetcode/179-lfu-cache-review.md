# LeetCode 460 LFU 缓存（复习）

## 我的思路（45分钟）
- 每个频率 freq 维护一个环形双向链表，对应频率的节点存到各自的链表里
- 全局维护一个最低频率 min_freq 和一个存节点的哈希表
- get：把节点从旧频率桶取出放到新桶头部；如果移动完旧桶没有节点了，就把 min_freq 加 1
- put 满容量时：删除 min_freq 桶的尾部节点（最久未用）；容量未满时：新节点插到频率为 1 的桶中，min_freq 重新置 1
- 大致思路还算清楚，不过实现起来确实复杂，即使拆分了几个函数也还是花了很多时间调试，最后结合了一点旧代码帮助排查，但和旧代码的拆分逻辑整体不同

## 代码
```python
class Node:
    __slots__ = 'prev', 'next', 'key', 'value', 'freq'
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.freq = 1

class LFUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}                  # key -> Node
        self.min_freq = 1
        def new_list():                  # 环形双向链表（dummy 头）
            dummy = Node()
            dummy.prev = dummy
            dummy.next = dummy
            return dummy
        self.freq_to_dummy = defaultdict(new_list)   # freq -> 桶

    def inc_freq(self, node):            # 脱离旧桶 + 频率+1（含 min_freq 维护）
        node.prev.next = node.next
        node.next.prev = node.prev
        dummy = self.freq_to_dummy[node.freq]
        if dummy.prev == dummy:          # 旧桶空了
            del self.freq_to_dummy[node.freq]
            if node.freq == self.min_freq:
                self.min_freq += 1
        node.freq += 1

    def move_node(self, node):           # 插入当前频率桶的头部
        dummy = self.freq_to_dummy[node.freq]
        node.next = dummy.next
        node.prev = dummy
        dummy.next.prev = node
        dummy.next = node

    def get(self, key: int) -> int:
        node = self.cache.get(key)
        if not node:
            return -1
        self.inc_freq(node)
        self.move_node(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.value = value
            self.inc_freq(node)
            self.move_node(node)
            return
        if len(self.cache) == self.capacity:
            dummy = self.freq_to_dummy[self.min_freq]
            del self.cache[dummy.prev.key]         # 删 min_freq 桶尾部
            node = dummy.prev
            node.prev.next = node.next
            node.next.prev = node.prev
            if dummy == dummy.prev:                # 桶空了
                del self.freq_to_dummy[self.min_freq]
        new_node = Node(key, value)
        self.move_node(new_node)
        self.cache[key] = new_node
        self.min_freq = 1
```

## 关键
- min_freq 的三个维护时机：get/put 命中时旧桶空则 +1（且只在与原 min_freq 相等时）；put 新节点时重置为 1；删尾部后桶空则删桶
- 删除策略：min_freq 桶的 dummy.prev（尾部 = 该频率最久未用）

## 教训
- 复习：45 分钟：思路清楚但实现复杂，LFU 是设计题里"结构复合"的代表：哈希 + 每桶一条链表 + 全局变量，拆函数（inc_freq/move_node）方向对，但调试成本仍然高