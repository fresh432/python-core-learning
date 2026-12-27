# LeetCode 918 环形子数组的最大和

## 我的思路（33分钟）
- 前15分钟：想用贪心法遍历两圈，累加遍历过的数字，累加后小于 0 就放弃前面的归零，不过通过不了：环形数组两端可能还保留负数但累加和为正值，导致拿不到最大和的结果
- 看提示：分成跨环和不跨环两种情况，18分钟写出
- 不跨环：正常用 Kadane 求子数组最大和（能选的子数组是数组中心的连续段，要尽量保证中心连续段总和更大）
- 跨环：用 Kadane 求子数组最小和，再用数组总和减去最小和，跨环时选中的是数组两端的两个连续段，中间是被包裹的未选择子数组，要使选中段和最大就要使未选段和最小
- 最后对跨环和不跨环结果取最大。注意点：数组全为负数时跨环情况会出错，需特殊判断，不跨环结果为 0 就说明没有正数，直接返回数组最大值

## 代码
```python
class Solution:
    def maxSubarraySumCircular(self, nums: list[int]) -> int:
        cur_max = cur_min = total = max_sum = min_sum = nums[0]
        for x in nums[1:]:
            total += x
            cur_max = max(x, cur_max + x)
            cur_min = min(x, cur_min + x)
            max_sum = max(max_sum, cur_max)
            min_sum = min(min_sum, cur_min)
        if max_sum < 0:                    # 全负数：跨环解非法
            return max_sum
        return max(max_sum, total - min_sum)
```

## 教训
- 看到"环形子数组最大和" → max(Kadane 最大和， 总和 − Kadane 最小和），全负数特判
- 自己前15分钟的卡点：贪心绕两圈对"两端留负"失效，环形问题的标准拆解就是"不跨环 + 跨环（total − 反向最值）"，绕圈贪心不可靠