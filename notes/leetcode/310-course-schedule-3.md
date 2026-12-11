# LeetCode 630 课程表 III

## 我的思路（20分钟）
- 题意：在学期内（每门课有持续时长和 ddl）学习尽可能多的课程
- 前15分钟：先想到按 ddl 升序排序，想学尽可能多的课就要先学 ddl 靠前的，然后卡住；看提示"当目前学时超过当前 ddl 时，把时长最长的那门课取消掉"
- 后5分钟实现：大顶堆维护当前已选课程的时长。按 ddl 升序遍历：总时长 + 当前课 ≤ ddl 则选（入堆、累计时长）；若超过且当前课时长比堆中最长课还短，则弹出堆顶（最长课）、用当前课替换
- 正确性：已按 ddl 升序，替换时 ddl 也在延长，且新课比旧课短，替换后的总时长不会超过当前课程的 ddl

## 代码
```python
class Solution:
    def scheduleCourse(self, courses: List[List[int]]) -> int:
        heap = []
        total_time = 0
        courses.sort(key=lambda x: x[1])    # 按 ddl 升序
        for c, ddl in courses:
            if total_time + c <= ddl:       # 能选就选
                total_time += c
                heapq.heappush(heap, -c)  # 存负时长 = 大顶堆
            elif heap and c < -heap[0]:     # 反悔：用短课替换最长课
                total_time += heapq.heappop(heap) + c
                heapq.heappush(heap, -c)
        return len(heap)
```

## 关键
- 反悔式贪心：按 ddl 排序后尽量选；超限时"用当前更短的课替换已选最长的课"，等效于总时长只减不增
- 堆存负时长（Python heapq 是最小堆，取负实现最大堆）
- 时间 O(n log n)：排序 + 每课最多一次入堆一次弹堆

## 教训
- 看到"带 deadline 的最大任务数" → ddl 排序 + 大顶堆反悔替换，贪心选不满时，"替换已选中最劣的"比"直接跳过"更优
- 和 452 对比：452 是排序后纯贪心（选一支箭覆盖最多），630 多了"堆反悔"机制，"先尽量选、超限再反悔"是贪心题的进阶形态
- 自己卡住的点：只想到排序没想到替换，看到"超过限制"时不要只想"跳过当前"，要想"换掉已选中最拖累的"