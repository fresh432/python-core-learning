# LeetCode 25 K 个一组翻转链表（复习）

## 我的思路（27分钟）
- 每次翻转一组：哨兵 ht 放在被翻转的这组 k 个节点的前面，哨兵 hd 放在当前被反转的这组节点的第一个节点，一个全局指针 pre 进行翻转
- 先用统计节点对后续节点计数，不够 k 个直接返回；够 k 个就翻转这组
- 翻转完后：pre 到了下一组要反转的第一个节点位置，翻转时构建的临时节点 tmp 到了刚才被反转完的第一个节点（即原第 k 个节点）位置
- 用之前保存的 ht 连接 tmp（上一组尾部接本组新头）、hd 连接 pre（本组原头接下一组），更新 ht = hd 完成本组翻转
- 所有可翻转组翻转完后，返回最开始的头部哨兵 ans.next
- 大致翻转流程还记得一点，但头尾拆分拼接的细节还是看了之前提交的代码

## 代码
```python
class Solution:
    def reverseKGroup(self, head: ListNode | None, k: int) -> ListNode | None:
        ans = ListNode(next=head)   # 全局头哨兵
        pre = head                  # 当前组的"工作指针"
        ht = ans                    # 上一组的尾（初始为哨兵）

        while pre:
            t = None                # 组内翻转的头插暂存
            count = 0
            hd = pre                # 本组原头（翻转后变尾）
            cur = pre
            while cur and count < k:    # 统计后续节点数
                cur = cur.next
                count += 1
            if count != k:              # 不足 k 个，保持原样
                return ans.next

            while count > 0:            # 组内 k 个头插翻转
                tmp = pre
                pre = pre.next
                tmp.next = t
                t = tmp
                count -= 1

            hd.next = pre               # 本组尾（原头 hd）接下一组头
            ht.next = tmp               # 上一组尾接本组新头
            ht = hd                     # 哨兵前进到本组尾
        return ans.next
```

## 关键
- 组内：k 次头插翻转（tmp 依次前插到 t）
- 组间两个连接 + 一个推进：hd.next = pre（本组尾接下一组头）、ht.next = tmp（上组尾接本组新头）、ht = hd（哨兵前进）

## 教训
- 复习： 27 分钟：组内翻转流程记得，头尾拼接的"两连接一推进"细节模糊，靠看了旧代码