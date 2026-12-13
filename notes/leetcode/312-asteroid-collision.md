# LeetCode 735 行星碰撞

## 我的思路（15分钟）
- 用栈存行星，遍历所有行星尝试入栈。只有方向相向的行星才会碰撞
- 内层循环：当前行星与栈顶相向时（栈顶为正、当前为负），当前行星只有把栈中所有相向的行星撞碎出栈后才能入栈；如果自己被撞碎就不能入栈；当前行星不与栈中行星相向或栈空则直接入栈
- 最后返回栈中剩余行星

## 代码
```python
class Solution:
    def asteroidCollision(self, asteroids: list[int]) -> list[int]:
        stack = []
        for a in asteroids:
            while stack and stack[-1] > 0 and a < 0:
                top = stack[-1]
                if top > -a:      # 栈顶更大，当前行星撞碎
                    break
                stack.pop()       # 当前行星更大，栈顶撞碎，继续比
                if top == -a:     # 同归于尽
                    break
            else:                 # 未发生碰撞：栈空 / 同向 / 当前为正
                stack.append(a)
        return stack
```

## 关键
- 碰撞条件只有一个方向：栈顶 > 0 且当前 < 0（向右的撞向左的）
- while...else 结构：while 未 break（栈空或不相向）才入栈，这是处理"碰撞后可能还能入栈"的简洁写法

## 教训
- 看到"相向碰撞/消除" → 栈；碰撞方向条件写准（栈顶正、当前负）
