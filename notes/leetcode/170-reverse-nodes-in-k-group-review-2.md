# LeetCode 25 K 个一组翻转链表（复习）

## 我的思路（10分钟）
- 维护每次要翻转的那组节点的头节点和上一组的尾节点
- 翻转前先用计数节点探测一遍，不足 k 个节点直接返回链表；满足就利用哨兵进行头插翻转
- 用之前维护的前一组尾节点接上当前这组翻转前的尾节点（即本组新头），用翻转前的头节点（本组新尾）接上哨兵节点（下一组头），更新上一组尾节点为当前这组翻转完的尾节点

## 代码
```python
class Solution:
    def reverseKGroup(self, head: ListNode | None, k: int) -> ListNode | None:
        ans = ListNode(next=head)
        prev_tail = ans          # 上一组的尾
        dummy = head             # 待翻转组的头（工作指针）
        while prev_tail:
            cur_head = dummy     # 本组翻转前的头
            cnt = cur_head
            count = 0
            while cnt and count < k:    # 探测够不够 k 个
                cnt = cnt.next
                count += 1
            if count != k:
                return ans.next
            tail = None
            for _ in range(k):          # 组内 k 次头插翻转
                tmp = dummy
                dummy = dummy.next
                tmp.next = tail
                tail = tmp
            prev_tail.next = tail       # 上组尾 → 本组新头
            prev_tail = cur_head        # 哨兵前进到本组新尾
            cur_head.next = dummy       # 本组尾 → 下一组头
        return ans.next
```

## 教训
- 复习：10 分钟（27 → 10），这次组间拼接三件套（prev_tail.next = tail、prev_tail = cur_head、cur_head.next = dummy）独立写出