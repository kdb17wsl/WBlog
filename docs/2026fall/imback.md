---
title: 回归之战
createTime: 2026/11/23 22:01:38
permalink: /article/r3rknlu6/
---
# 回归之战

回归首场拿下三杀，虽然罚时很区。。。

## [4121. 使数组中所有元素相等的最小成本](https://leetcode.cn/problems/minimum-cost-to-make-all-array-elements-equal/)

分析完即可规约问题为：寻找最长的连续相等子数组。设最长连续相等子数组每项的值都为$nums[i]$，长度为$n$，则最终答案为

$$(length(nums) - n) \times nums[i]$$

注意最终选取的下标$i$要满足下标$0 < i < 1$，所以每次我们找到一个子数组$(start, i)$时，都要用`max(start, 1) <= min(i, n - 2)`来计算该区间是否和合法区间有交集。

## [4122. 信号激活的最早时刻](https://leetcode.cn/problems/earliest-signal-activation-times/)

十分像Dijkstra的一道题，我也照着[模板](https://oi-wiki.org/graph/shortest-path/#dijkstra-%E7%AE%97%E6%B3%95)写了一遍（当然不是抄的，前一天晚上刚练了）。

一开始照抄Dijkstra我是想每个节点存储激活时间，只有激活了才将节点推入优先队列。可是这样会导致：

- A 在 0 激活，边 A->v 延迟 100，信号 100 到达 v
- B 在 1 激活，边 B->v 延迟 0，信号 1 到达 v

若 requiredSignals[v]=2，v 应等两个信号都到，即时刻 100 激活。
但可能先处理 A，再处理 B，然后在 B 处直接得到 1+0=1，错误地认为 v 在 1 激活。

所以，我们的节点存放的应该是当前时间，每次经过都将其推入。用数组`activated[]`记录是否激活，只要激活就可以不用再管它了。

## [4123. 删除数组的最小代价](https://leetcode.cn/problems/minimum-cost-to-delete-array/)

压轴题，当时没时间做了，后来发现没那么难。

这题可以规约一下。既然要把整个数组删掉，那么首尾两个元素是必然要算进答案中的。中间怎么删除其实随意，所以我们的目的就是找到偶数个数字，使他们和最小，很自然想到将所有负数取出来。为了锻炼自己，我们还使用状态机DP来写。我们用数组`dp0[i]`表示从`nums[1..i - 1]`选偶数个数的最小和，`dp1`表示选奇数个的最小和。

状态转移方程为：

$$
\begin{aligned}
dp_0[0] &= 0, \\
dp_1[0] &= +\infty, \\
dp_0[i] &= \min\bigl(dp_0[i-1],\ dp_1[i-1] + nums[i]\bigr), \\
dp_1[i] &= \min\bigl(dp_1[i-1],\ dp_0[i-1] + nums[i]\bigr),
\qquad 1 \le i \le n-2.
\end{aligned}
$$

初始时还没有处理任何元素时`dp0[0] = 0`，因为可以一个元素都不选，而 0 是偶数个元素，代价为 0。
`dp1[0] = INF`，因为没有元素时，不可能选出奇数个元素，所以这个状态是不可达的，用无穷大表示。

```c++
long long minCost(vector<int>& nums) {
    int n = nums.size();
    vector<long long> dp0(n, 0), dp1(n, LLONG_MAX / 2);
    for (int i = 1; i < n - 1; i++) {
        dp0[i] = min(dp0[i - 1], dp1[i - 1] + nums[i]);
        dp1[i] = min(dp1[i - 1], dp0[i - 1] + nums[i]);
    }

    return nums[0] + nums[n - 1] + dp0[n - 2];
}
```
