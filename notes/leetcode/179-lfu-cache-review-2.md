# LeetCode 460 LFU 缓存（复习）

## 我的思路（30分钟）
- 给每个频率维护一个双向链表，用哈希表存 key → 节点
- get 或 put 已有 key：移动被调用的节点到频率大一号的链表头部
- put 新增：构建新节点放到频率为 1 的链表头部，同时把最小频率拨回 1
- 添加前容量已满：先删掉最小频率链表中的尾部节点
- 每次移动节点到新链表后，如果旧链表为空且该链表对应的频率等于最小频率，就把最小频率加一
- 坑：节点初始化时的默认频率和移动链表中的频率操作没对齐，花了 5 分钟调试

## 代码
```python
class Node:
    __slots__ = 'prev', 'next', 'key', 'value', 'freq'
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.freq = 0              # 初始 0：move 时先 +1 再入桶，"移动即升频"

class LFUCache:
    def __init__(self, capacity: int):
        self.min_freq = 1
        self.capacity = capacity
        self.cache = {}
        def new_list():
            dummy = Node()
            dummy.prev = dummy
            dummy.next = dummy
            return dummy
        self.freq_to_dummy = defaultdict(new_list)

    def move_node(self, node):     # 升频 + 插入新桶头部（二合一）
        node.freq += 1
        dummy = self.freq_to_dummy[node.freq]
        node.prev = dummy
        node.next = dummy.next
        dummy.next.prev = node
        dummy.next = node

    def remove_node(self, node):   # 脱离旧桶 + 桶空时维护 min_freq
        node.prev.next = node.next
        node.next.prev = node.prev
        if node.prev.next == node.prev and self.min_freq == node.freq:
            self.min_freq += 1

    def get(self, key: int) -> int:
        node = self.cache.get(key)
        if not node:
            return -1
        self.remove_node(node)
        self.move_node(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        node = self.cache.get(key)
        if node:
            node.value = value
            self.remove_node(node)
            self.move_node(node)
        else:
            if len(self.cache) == self.capacity:
                dummy = self.freq_to_dummy[self.min_freq]
                node = dummy.prev            # min_freq 桶尾部 = 最久未用
                del self.cache[node.key]
                self.remove_node(node)
                if dummy == dummy.prev:      # 桶空则删桶
                    del self.freq_to_dummy[node.freq]
            new_node = Node(key, value)
            self.move_node(new_node)         # freq 0→1 入桶
            self.cache[key] = new_node
            self.min_freq = 1
```

## 教训
- 复习：30 分钟（45 → 30），这次换了拆分方式：move_node 内含升频（移动即升频）、remove_node 负责脱桶和 min_freq 维护
- 踩坑：节点初始化频率（0）、+1 时机（移动时）、入桶对应关系（freq 已是目标桶），三处约定必须一致