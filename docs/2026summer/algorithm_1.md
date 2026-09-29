---
title: 算法小记1
createTime: 2026/09/28 22:56:39
permalink: /article/jhcjny4s/
---
# 算法小记1

这学期又开算法课，简单记录。

## [P5788 【模板】单调栈](https://www.luogu.com.cn/problem/P5788)

许久不做算法题手生，单调栈都写不熟练了。这题思路就是存单调递减的单调栈。每当有比栈顶大的元素，说明栈顶的`f`找到了。正常来讲最后要将栈内元素都输出，但是这题要求直接输出`0`即可。

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

stack<int> stk;

int n;

int main() {
  int n;
  cin >> n;
  vector<int> a(n);
  for (int i = 0; i < n; i++) cin >> a[i];

  vector<int> f(n, 0);
  stack<int> stk;

  for (int i = 0; i < n; i++) {
    while (!stk.empty() && a[stk.top()] < a[i]) {
      f[stk.top()] = i + 1;
      stk.pop();
    }
    stk.push(i);
  }

  for (int i = 0; i < n; i++) {
    if (i) cout << ' ';
    cout << f[i];
  }
  cout << '\n';
  return 0;
}
```

## [11059 - Maximum Product](https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&page=show_problem&problem=2000)

虽然可暴力解决，但还是要复习一下动态规划。这题就是典型的“求最大子序列乘积”，相比于求和难点在于乘法可能会被负数影响。所以相比于求和，我们同时要维护`m(a)x`和`m(i)n`变量。

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

int kase = 0;
int N;
long long ans;
vector<int> seq;
long long mx, mn;

int solve() {
  mx = 0;
  mn = 0;
  ans = 0;
  seq.resize(N);
  for (int i = 0; i < N; i++) {
    scanf("%d", &seq[i]);
  }
  for (int i = 0; i < N; i++) {
    long long x = seq[i];
    long long prev_mx = mx;
    long long prev_mn = mn;

    long long c1 = x;
    long long c2 = prev_mx * x;
    long long c3 = prev_mn * x;

    mx = max({c1, c2, c3});
    mn = min({c1, c2, c3});

    if (mx > ans) {
      ans = mx;
    }
  }

  printf("Case #%d: The maximum product is %lld.\n\n", ++kase, ans);
  return 0;
}

int main() {
  while (scanf("%d", &N) == 1) {
    solve();
  }
}
```

## [Ignatius and the Princess II](https://acm.hdu.edu.cn/showproblem.php?pid=1027)

这题考的是按顺序输出全排列，我们当然可以直接用`next_permutation()`，但为了锻炼自己还是手搓一下吧。

简单写个序列来模拟一下，以 $1\ 3\ 5\ 4\ 2$ 为例，求它的下一个排列。

先从右往左找第一对升序 $a[i] < a[i + 1]$，此时

$$
1\ 3\ 5\ 4\ 2 \qquad i = 1,\ a[i] = 3
$$

再在 $a[i]$ 右侧从右往左找第一个大于 $a[i]$ 的元素 $a[j]$，也就是最小的大于 $a[i]$ 的元素：

$$
a[j] = 4, \qquad j = 3
$$

交换二者：

$$
1\ 3\ 5\ 4\ 2 \longrightarrow 1\ 4\ 5\ 3\ 2
$$

最后把 $i + 1$ 之后的后缀反转成升序：

$$
1\ 4\ \underline{5\ 3\ 2} \longrightarrow 1\ 4\ 2\ 3\ 5
$$

于是得到下一个排列 $1\ 4\ 2\ 3\ 5$。若序列本身已完全递减，说明它已是最后一个排列，此时直接整体反转回到最小排列：

$$
5\ 4\ 3\ 2\ 1 \longrightarrow 1\ 2\ 3\ 4\ 5
$$

### 解答


```C++
#include <bits/stdc++.h>
using namespace std;

// 返回 false 表示已是最后一个排列（此时序列被复原成升序）
bool my_next_permutation(vector<int>& a) {
  int n = a.size();
  if (n <= 1) return false;

  int i = n - 2;
  while (i >= 0 && a[i] >= a[i + 1]) i--;
  if (i < 0) {
    reverse(a.begin(), a.end());     // 与 std 行为一致：回到最小排列
    return false;
  }

  int j = n - 1;
  while (a[j] <= a[i]) j--;

  swap(a[i], a[j]);

  reverse(a.begin() + i + 1, a.end());
  return true;
}

int main() {
    int N, M;
    while (cin >> N >> M) {
        vector<int> arr(N);
        iota(arr.begin(), arr.end(), 1);
        for (int i = 1; i < M; i++) {
            my_next_permutation(arr);
        }
        for (int i = 0; i < N; i++) {
            if (i > 0) cout << ' ';
            cout << arr[i];
        }
        cout << '\n';
    }
    return 0;
}
```

## [P1157 组合的输出](https://www.luogu.com.cn/problem/P1157)

回忆一下当年我是怎么做组合的，[意气风发的答案](../2026winter/2026_1_15.md#组合)，可惜这里不是字典序。不过字典序也简单，参考[全排列](../2026winter/2026_1_15.md#全排列)，只不过把`swap()`换成选数字。

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

int n, r;
int arr[1000024];
vector<int> ans;

void combination(int start, int len) {
  if (len == r) {
    for (int i = 0; i < r; i++) {
      printf("%3d", ans[i]);
    }
    printf("\n");
    return;
  }
  for (int i = start + 1; i <= n; i++) {
    if (n - i + 1 < r - len) break; // 剪枝
    ans.push_back(i);
    combination(i, len + 1);
    ans.pop_back();
  }
}

int main() {
  cin >> n >> r;
  combination(0, 0);
  return 0;
}
```

## [Joseph](http://poj.org/problem?id=1012)

也是一道暴力题，但是许多暴力题的特点都是：看似不用动脑，实则需要简单动动脑子。因为暴力之间亦有差距。

对于每个$n$，暴力模拟出每个$m$的时间复杂度是$O(n \cdot m)$。对于$m$我们当然需要从$\frac{n}{2} + 1$开始模拟，如果每次查询都算一遍那必然TLE。所以我们需要一个`precompute()`函数，提前计算好。是不是想到了素数筛？

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

int k;
int ans[1000024];

bool check(int k, int m) {
  int n = 2 * k;
  int pos = 0;
  for (int i = 0; i < k; i++) {
    pos = (pos + m - 1) % (n - i);
    if (pos < k) return false;
  }
  return true;
}

int precompute() {
  for (int i = 1; i < 14; i++) {
    int m = i + 1;
    while (!check(i, m)) {
      m++;
    }
    ans[i] = m;
  }
  return 0;
}

int solve() {
  cout << ans[k] << '\n';
  return 0;
}

int main() {
  precompute();
  while (cin >> k && k) {
    solve();
  }
}
```

## [P1908 逆序对](https://www.luogu.com.cn/problem/P1908)

很有意思的一道题，有很多种解法。归并排序、树状数组（线段树）、平衡树（这个我还不知道具体怎么办，留个坑）等等。这里介绍一下归并排序写法，顺带也复习一下归并排序原理和板子。

由归并排序性质我们可以发现，`merge` 时左右两半各自已经有序。当右半部分的元素 $a[j]$ 小于左半部分的 $a[i]$ 时，说明左半部分从 $a[i]$ 到 $a[mid]$ 的每一个元素都大于 $a[j]$：

$$
a[i] > a[j], \quad a[i + 1] > a[j], \quad \ldots, \quad a[mid] > a[j]
$$

它们各自与 $a[j]$ 构成一个逆序对，因此这一次贡献的数量为

$$
mid - i + 1
$$

而任意一个逆序对 $(a[p], a[q])$（$p < q$ 且 $a[p] > a[q]$）有且仅有一次机会出现在同一层 `merge` 的左右两半中，此时左半已有序，计数恰好为它的贡献。所以把每层的贡献累加就是答案。复杂度与归并排序同阶：

$$
O(n \log n)
$$

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

int n;
int arr[10000024];
int aux[10000024];

long long revcnt = 0;

int merge(int l, int r, int mid) {
  int i = l, j = mid + 1, k = l;
  while (i <= mid && j <= r) {
    if (arr[i] <= arr[j]) {
      aux[k++] = arr[i++];
    } else {
      revcnt += (mid - i + 1);
      aux[k++] = arr[j++];
    }
  }
  while (i <= mid) {
    aux[k++] = arr[i++];
  }
  while (j <= r) {
    aux[k++] = arr[j++];
  }
  memmove(arr + l, aux + l, (r - l + 1) * sizeof(int));
  return 0;
}

int merge_sort(int l, int r) {
  if (l >= r) return 0;
  int mid = l + (r - l) / 2;
  merge_sort(l, mid);
  merge_sort(mid + 1, r);
  return merge(l, r, mid);
}

int main() {
  cin >> n;
  for (int i = 0; i < n; i++) {
    cin >> arr[i];
  }
  merge_sort(0, n - 1);
  cout << revcnt;
}
```

## [P1115 最大子段和](https://www.luogu.com.cn/problem/P1115)

是的我就是太久没做题，手太生了。。。经典动态规划，为了解释清楚我就不滚动变量了，老老实实写个dp解法。

设 $dp[i]$ 表示以 $a[i]$ 结尾的最大子段和，那么 $a[i]$ 要么接在前一段后面，要么自己另起一段：

$$
dp[i] = \max(dp[i - 1] + a[i],\ a[i])
$$

答案就是所有 $dp[i]$ 的最大值，注意初值不能取 $0$（否则全是负数时会得到空段的和 $0$）：

$$
\text{ans} = \max_{1 \le i \le n} dp[i]
$$

### 解答

```C++
#include <bits/stdc++.h>
using namespace std;

int n;
int arr[10000024];
long long dp[10000024];

int main() {
  cin >> n;
  for (int i = 0; i < n; i++) {
    cin >> arr[i];
  }

  dp[0] = arr[0];
  long long ans = dp[0];
  for (int i = 1; i < n; i++) {
    dp[i] = max(dp[i - 1] + arr[i], (long long)arr[i]);
    ans = max(ans, dp[i]);
  }

  cout << ans << '\n';
  return 0;
}
```
