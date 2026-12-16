# 信息学竞赛课堂笔记总结（Infor Class Week 1–10）

> **文档说明**
> - 资料来源：本目录下 `Infor Class Week 1 Notes.pdf` 到 `Infor Class Week 10 Notes.pdf`，共 10 个文件、41 页，均为 Xournal++ 导出的课堂笔记，内容包括打印的题面和代码，以及手写的批注和板书。
> - 正文中的出处统一写成 **【W周次 p页码】**，例如【W4 p4】表示第 4 周笔记第 4 页。
> - 引用块 `> 📌 补充知识` 中的内容**不是课堂原有内容**，是为了帮助理解而补充的，请与课堂内容区分开。
> - 引用块 `> ⚠️ 勘误 / 存疑` 标出笔记中的笔误、代码错误或值得商榷的结论。第 12 章有完整汇总。
> - 笔记中的代码均为 **Python**，本文也统一使用 Python。凡是标注「补充实现」的代码，都已在本地用小样例运行验证。

---

## 目录

1. [课程概览](#1-课程概览)
2. [搜索与回溯：DFS / BFS / 状态空间](#2-搜索与回溯dfs--bfs--状态空间)
3. [精确覆盖与舞蹈链（Dancing Links）](#3-精确覆盖与舞蹈链dancing-links)
4. [动态规划与贪心](#4-动态规划与贪心)
5. [并查集（Disjoint Set Union）](#5-并查集disjoint-set-union)
6. [最短路径](#6-最短路径)
7. [生成树：MST 与最小树形图](#7-生成树mst-与最小树形图)
8. [线段树（Segment Tree）](#8-线段树segment-tree)
9. [图的连通性：Tarjan 求桥与边双连通分量](#9-图的连通性tarjan-求桥与边双连通分量)
10. [二分图匹配](#10-二分图匹配)
11. [知识点之间的联系](#11-知识点之间的联系)
12. [笔记勘误与存疑汇总](#12-笔记勘误与存疑汇总)
13. [学习总结与后续建议](#13-学习总结与后续建议)

---

## 1. 课程概览

### 1.1 各周内容一览

| 周次 | 主要主题 | 代表例题 / 要点 |
|---|---|---|
| W1 | DP 入门、贪心、DFS 回溯 | 找零付款问题；不规则棋盘放棋子；8 数码题面 |
| W2 | BFS、状态空间搜索、回溯 | 8 数码（反向 BFS 预处理）；最短且字典序最小的 8 数码；正十二面体上的哈密顿回路；精确覆盖题面 |
| W3 | 精确覆盖、舞蹈链 DLX | 暴力 $O(2^N\cdot MN)$；十字链表；REMOVE/RECOVER/DANCE；数独建模 |
| W4 | DLX 建模、最短路 | 计分数独；三角形拼板；Dijkstra / Bellman-Ford / Floyd-Warshall；回牛棚；邀请卡（正反图） |
| W5 | 并查集 | 平面点连通；带权 DSU（前缀和关系）；带截止时间的作业调度；离线删边；真话者与说谎者（DSU + 背包计数） |
| W6 | 最小生成树 | Kruskal / Prim；Agri-Net；卡车历史；空间站；MST 唯一性与次小生成树 |
| W7 | 线段树 | 区间和 / 最值；懒标记；区间开方；村庄摧毁；花瓶（线段树上二分）；DFS 序；贴海报（离散化）；仿射变换懒标记 |
| W8 | MST 进阶、最小树形图 | 免费边比值最大化（MST + 路径最大边）；朱刘算法；打井引水；不定根树形图；MST 计数 |
| W9 | Tarjan、桥、边双连通 | 求桥模板；最小代价炸桥；加边使图边双连通；加一条边使桥最少（树的直径） |
| W10 | 二分图最大匹配 | 车的放置；增广路；Kuhn 算法；「重要格子」；带墙的车放置 |

**文件读取情况**：10 个 PDF 全部成功读取。打印文字用 `pdftotext` 提取，手写批注逐页看图识别。以下 6 页是空白页：W2 p5、W6 p4、W7 p5、W8 p5、W9 p3、W10 p3。以下题目在相邻两周重复出现，本文合并为一处：8 数码题面（W1 p2 与 W2 p1）、精确覆盖题面（W2 p4 与 W3 p1）、计分数独图（W3 p5 与 W4 p1）。

### 1.2 知识全景图

```mermaid
flowchart LR
    A["搜索基础<br/>DFS / BFS / 回溯<br/>(W1-W2)"] --> B["精确覆盖 + 舞蹈链<br/>(W3-W4)"]
    A --> T["Tarjan 求桥<br/>(W9)"]
    A --> K["Kuhn 二分匹配<br/>(W10)"]
    A --> ST["线段树 + DFS 序<br/>(W7)"]
    D["DP 与贪心<br/>(W1, W5)"] --> U["并查集 DSU<br/>(W5)"]
    U --> M["最小生成树<br/>(W6)"]
    SP["最短路<br/>(W4)"] --> M
    M --> MA["最小树形图 / MST 进阶<br/>(W8)"]
    T --> TD["桥树 + 树的直径<br/>(W9)"]
```

### 1.3 课程主线

课程大致分成两段：

1. **前半段（W1–W4）：搜索。** 从朴素的 DFS 回溯和 BFS 状态空间搜索出发，过渡到 Knuth 的舞蹈链。舞蹈链的本质是在高效数据结构上做回溯。
2. **后半段（W4–W10）：图论与数据结构。** 依次讲最短路、并查集、最小生成树、线段树、最小树形图、Tarjan 求桥、二分图匹配。

贯穿整门课的方法是**建模转化**：把原问题改写成一个已知的标准问题。例如数独可以转成精确覆盖，打井引水可以转成最小树形图，车的放置可以转成二分图匹配，子树操作可以转成区间操作，加边消桥可以转成求树的直径。

---

## 2. 搜索与回溯：DFS / BFS / 状态空间

### 2.1 深度优先搜索与回溯（DFS / Backtracking）

**1. 基本概念。** 回溯是用 DFS 系统地枚举所有可能的决策序列：做出一个选择，递归下去，返回时撤销这个选择（恢复现场），再尝试下一个选择。

**2. 核心模板（W1、W2 两份代码的共同结构）**

```text
dfs(状态):
    if 到达终止条件: 记录答案; return
    for 每个可行选择:
        if 不合法: continue
        标记选择          # visited[v] = True / cols_used[c] = True / path.append(v)
        dfs(下一状态)
        撤销选择          # 恢复现场
```

#### 例题 1：不规则棋盘放棋子【W1 p2】

**题意。** 棋盘形状不规则，`#` 表示可以放棋子的格子。棋盘位于 $n\times n$ 的范围内（$n\le 8$）。要放 $k$ 个相同的棋子，任意两个不同行、不同列，求方案数。输入以 `-1 -1` 结束。

**思路。** 逐行决策：当前行要么不放（`dfs(row+1, placed)`），要么放在某个可用且该列尚未占用的 `#` 格上。笔记标注的复杂度为 $O({}^{n}P_{k})$，即排列数。

**课堂代码（已修正，修正点见下方勘误）：**

```python
while True:
    n, k = map(int, input().split())
    if (n, k) == (-1, -1): break
    board = [input() for _ in range(n)]

    ans = 0
    cols_used = [False] * n
    def dfs(row, placed):
        nonlocal ans            # 笔记提示：查一下 nonlocal，递归中很有用
        if placed == k:
            ans += 1
            return
        if row == n: return
        dfs(row + 1, placed)                    # 本行不放
        for col in range(n):
            if board[row][col] == '.' or cols_used[col]:
                continue
            cols_used[col] = True               # 原笔记写作 col_used[i]
            dfs(row + 1, placed + 1)
            cols_used[col] = False              # 回溯：恢复现场

    dfs(0, 0)
    print(ans)
```

> ⚠️ **勘误【W1 p2】**：原代码前面定义的是 `cols_used`，循环内却写成 `col_used[i] = True / False`。变量名不一致，下标 `i` 也未定义，运行时会报 `NameError`，正确写法是 `cols_used[col]`。另外，`placed == k` 的判断放在 `row == n` 之前是对的：放满 $k$ 个就立即计数，不必走到最后一行。

#### 例题 2：正十二面体上的哈密顿回路【W2 p3–p4】

**题意。** 正十二面体有 12 个面、20 个顶点，每个顶点连 3 条边。20 座城市位于这些顶点上，输入给出每座城市的 3 个邻居。每次询问给出一个起点 $m$，要求按字典序输出所有从 $m$ 出发、经过其他每座城市恰好一次、最后回到 $m$ 的回路。笔记批注：每次询问的输出**恰好 60 行**。

**要点：**

- 把邻接表**排好序**，DFS 按从小到大的顺序扩展，输出自然就是字典序。
- 用 `path` 记录路径，`visited` 判重，回溯时同时撤销这两者。
- 笔记特别介绍了 Python 的**海象运算符** `:=`（walrus operator），可以在 while 条件中一边赋值一边判断。

```python
adj = {}
for i in range(1, 21):
    adj[i] = list(sorted(map(int, input().split())))

while (m := int(input())) != 0:
    path = [m]
    visited = [False] * 21      # 下标从 1 开始
    visited[m] = True
    count = [0]                 # 用列表包一层，嵌套函数里才能修改

    def dfs(u):
        if len(path) == 20:
            if m in adj[u]:                     # 最后一个点必须能回到起点
                count[0] += 1
                print(f"{count[0]}: " + " ".join(map(str, path + [m])))
            return
        for v in adj[u]:
            if visited[v]: continue
            visited[v] = True; path.append(v)
            dfs(v)
            path.pop(); visited[v] = False

    dfs(m)
```

> 📌 **补充知识**：笔记在 `len(path) == 20` 的分支里，只有 `m in adj[u]` 成立时才 `return`。不成立时会继续执行 for 循环，但此时所有顶点都已访问，循环不会做任何事，所以结果仍然正确。上面的版本把 `return` 移到 if 外面，逻辑更清楚。这里 `count = [0]` 的写法和例题 1 的 `nonlocal` 起同样的作用，都是为了在嵌套函数中修改外层变量。

### 2.2 广度优先搜索与状态空间（BFS / State Space Search）

**1. 基本概念。** BFS 按距离从近到远逐层扩展状态。在**无权图**（每步代价相同）中，BFS 第一次到达某个状态时走过的步数就是最短步数。

**2. 状态空间图。** 8 数码的每个棋盘布局是一个顶点，一次合法移动是一条边。笔记【W2 p1】画了「队列 A→B→C→D→E」逐个打勾的示意图，还画了一个与其他状态不连通的状态 F，表示从这个状态无法到达目标，也就是 `unsolvable`。

#### 例题 3：8 数码（单次求解，可能无解）【W1 p2、W2 p1】

**题意。** 输入一个 3×3 布局，`x` 表示空格。输出一串由 `u/d/l/r` 组成的移动序列（表示空格的移动方向），把布局变成 `12345678x`；如果做不到，输出 `unsolvable`。笔记标注 TL 5000 ms，ML 32768 kB。

**课堂思路（红笔批注）：**

1. 一次性**解出所有** 8 数码状态。
2. 对每个询问直接查表输出。

做法是从目标状态 `12345678x` 出发做**反向 BFS**，给每个可达状态记录一条到达目标的路径。

```python
from collections import deque

target = "12345678x"
bfs_tree = {target: ""}                 # 状态 -> 从该状态走到 target 的移动序列
q = deque([(target, target.index("x"))])
# BFS 是从 target 往回走：空格位置 +3 是在反向图上下移，
# 所以对应原问题中的 "u"（空格上移），其余方向同理
moves = [(-3, "d"), (3, "u"), (-1, "r"), (1, "l")]

while q:
    curr_state, pos = q.popleft()
    current_path = bfs_tree[curr_state]
    for offset, solution_char in moves:
        npos = pos + offset
        if npos < 0 or npos >= 9: continue
        if offset == -1 and pos % 3 == 0: continue     # 在最左列，不能再左移
        if offset == 1 and pos % 3 == 2: continue      # 在最右列，不能再右移
        state_list = list(curr_state)                  # 原笔记写作 current_state
        state_list[pos], state_list[npos] = state_list[npos], state_list[pos]
        new_state = "".join(state_list)
        if new_state not in bfs_tree:                  # 原笔记写作 is not in
            bfs_tree[new_state] = solution_char + current_path   # 新的一步放在路径最前面
            q.append((new_state, npos))

import sys
for s in sys.stdin:                                    # 原笔记写作 while (s := input())
    s = "".join(s.split())
    if not s: continue
    print(bfs_tree.get(s, "unsolvable"))
```

**为什么新字符要加在路径前面？** 反向 BFS 中，从状态 $A$ 扩展出新状态 $B$。在原问题里，$B$ 先走一步到 $A$，再沿着 $A$ 的路径走到目标。所以 $B$ 的解等于「$B\to A$ 这一步」接上「$A$ 的解」，新字符必须放在最前面。

> ⚠️ **勘误【W2 p1】**：① `curr_state` 和 `current_state` 混用，会报 `NameError`。② `is not in` 不是合法的 Python 语法，应为 `not in`。③ `while (s := input())` 读到文件末尾时会抛出 `EOFError`，改成 `for s in sys.stdin` 更稳妥。
>
> **验证结果**：修正后的代码一共到达 **181440** 个状态。对样例 `2 3 4 1 5 x 7 6 8` 输出 `ullddrurdllurrdlurd`，长度 19，模拟后确实能到达目标。笔记给出的样例输出是 `ullddrurdllurdruldr`，长度也是 19，两者都是最短解。原题应当接受任意合法解（特判）。

> 📌 **补充知识**：181440 = 9!/2。8 数码状态按逆序对的奇偶性分成两类，互相不可达，所以从任一状态出发恰好能到达一半的状态。这就是 `unsolvable` 的来源。

#### 例题 4：最短且字典序最小的 8 数码【W2 p2】

**题意。** 给出起始状态和目标状态，保证有解，$T\le 200$ 组。要求输出最短步数；步数相同时，输出字典序最小的移动序列。

**课堂思路（蓝笔批注）：**

> **Backwards BFS precomp + Forward DFS with depth capped**，DFS 部分贪心地按字典序优先选择。

具体分两步：

1. **反向 BFS 预处理**：从目标出发 BFS，得到每个状态到目标的精确距离 $dist$。
2. **正向限深 DFS**：从起点出发，每一步按字典序 `d < l < r < u` 尝试移动，只走满足 $dist(\text{下一状态}) = dist(\text{当前状态}) - 1$ 的方向。这些方向一定在某条最短路上，所以按字典序贪心选择第一个满足条件的方向即可，不需要回溯。

> 📌 **补充知识**：由于目标状态每组不同，可以把「数字 → 目标中的位置」做一次重标号，让所有询问共用同一个目标布局。这样一张 BFS 表就能服务所有询问。课堂笔记没有写到这一点。

### 2.3 DFS 与 BFS 对比

| 维度 | DFS / 回溯 | BFS |
|---|---|---|
| 数据结构 | 递归栈 | 队列（`collections.deque`） |
| 擅长 | 枚举**所有**方案（W1 棋盘、W2 哈密顿回路）、可行性判断 | 无权图的**最短步数**（W2 8 数码） |
| 字典序 | 按序扩展即可直接得到字典序 | 需要额外处理，例如 W2 p2 的「BFS 求距离 + DFS 按字典序贪心」 |
| 内存 | 与深度成正比 | 与一层的宽度或整个状态数成正比 |
| 课程后续 | 舞蹈链（W3）、Tarjan（W9）、Kuhn（W10）、DFS 序（W7）、树的直径（W9） | 路径最大边预处理也可以用 BFS（W8 p1 批注「DFS/BFS precomp」） |

---

## 3. 精确覆盖与舞蹈链（Dancing Links）

### 3.1 精确覆盖问题（Exact Cover）【W2 p4、W3 p1、W4 p1】

**定义。** 给定一个 $N\times M$ 的 0/1 矩阵（$1\le N,M\le 1000$），选出若干行，使**每一列在选中的行中恰好有一个 1**。

**输入格式。** 第一行是行数和列数，之后每行先给出这一行 1 的个数，再给出 1 所在的列号。输出选中的行数和行号，无解则输出 `NO`。

**样例：**

```text
6 7
3 1 4 7
2 1 4
3 4 5 7
3 3 5 6
4 2 3 6 7
2 2 7
```

答案是 `3 2 4 6`：第 2 行 {1,4}、第 4 行 {3,5,6}、第 6 行 {2,7} 恰好覆盖 1–7 列各一次。

**暴力复杂度。** 枚举所有行子集再逐个检查，是 $O(2^N\cdot MN)$【W3 p1】。

**手工回溯过程【W3 p1 下半页】。** 选一行 r，删去与 r 冲突的所有行和 r 覆盖的所有列，矩阵逐步缩小，最后变成空矩阵 `( )`，说明找到了一个解。舞蹈链要高效完成的，正是这种「删除 → 递归 → 恢复」的操作。

### 3.2 舞蹈链（Dancing Links, DLX）【W3 p2–p4】

**1. 背景。** 由 Donald E. Knuth 提出。笔记中顺带介绍了 Knuth 的其他贡献：设计了 TeX，推广了 big-O 记号。

**2. 数据结构：十字交叉的双向循环链表。** 矩阵中的每个 1 是一个结点 $i$，有四个指针：

```mermaid
flowchart TB
    U["U(i) 上"] <--> I(("i"))
    I <--> D["D(i) 下"]
    L["L(i) 左"] <--> I
    I <--> R["R(i) 右"]
```

- 左右指针 L/R 把同一**行**的结点串成环，上下指针 U/D 把同一**列**的结点串成环。
- 每一列有一个列头 $C_k$，所有列头和总头结点 0 通过 L/R 串成一行（见【W3 p3】中 0、C1…C4 与 R0…R4 的示意图）。
- 删除结点时，只改它左右（或上下）邻居的指针，**不改结点自身的指针**。所以按与删除相反的顺序再改回来，就能 $O(1)$ 恢复。笔记批注：RECOVER 就是 reversing remove。

**3. 基本操作【W3 p3】**

| 操作 | 作用 |
|---|---|
| `REMOVE(col)` | ① 把列头从列头链表中摘除；② 对该列每一个有 1 的行，把这一行的其他结点从它们各自的列中摘除 |
| `RECOVER(col)` | REMOVE 的逆操作，按相反顺序恢复 |
| `BUILD(sizeR, sizeC)` | 建立列头（笔记批注：trivial） |
| `INSERT(row, col)` | 在 (row, col) 处插入一个结点 |
| `DANCE()` | 递归搜索 |

**4. DANCE 过程【W3 p4】**

```mermaid
flowchart TD
    S["DANCE()"] --> A{"头结点 0 右边<br/>还有列吗？"}
    A -- "没有" --> OK["找到解，返回"]
    A -- "有" --> B["选 1 最少的列 c，REMOVE(c)"]
    B --> C["枚举列 c 中每个有 1 的行 r，<br/>把 r 加入答案，<br/>并 REMOVE r 上其他结点所在的列"]
    C --> D["递归 DANCE()"]
    D -- "成功" --> OK
    D -- "失败" --> E["恢复 r 涉及的列，<br/>尝试下一行"]
    E --> C
    C -- "所有行都失败" --> F["RECOVER(c)，返回失败"]
```

笔记的原话：Dancing is iteratively deleting + recovering rows/columns. ① 头结点右边没有列时得到解；② 选最少的列并删除；③ 枚举这一列中有 1 的每一行，作为选中的行；④ 递归调用 DANCE()，无解就恢复这一行，继续尝试；⑤ 全部无解则返回。

**5. 本质【W4 p1】：** Dancing Links = 在高效数据结构上做的**回溯（DFS）**。

**6. 复杂度。** 笔记写的是「Theoretical Complexity: $O(c^n)$, where $c\sim 1$」。

> ⚠️ **存疑【W3 p4】**：「$O(c^n)$，$c\approx1$」只是一种直观说法，意思是选最少列这个剪枝让实际搜索树分支很少。它不是严格的复杂度结论：精确覆盖是 NP 完全问题，DLX 在最坏情况下仍然是指数级的。

**7. 补充实现（Python，已用上面的样例验证，输出第 2、4、6 行）**

```python
class DLX:
    def __init__(self, ncols):                    # 0 号为总头结点，1..ncols 为列头
        n = ncols + 1
        self.L = [(i - 1) % n for i in range(n)]; self.R = [(i + 1) % n for i in range(n)]
        self.U = list(range(n)); self.D = list(range(n))
        self.C = list(range(n)); self.row = [0] * n; self.S = [0] * n   # S[c]：列 c 中 1 的个数

    def add_row(self, r, cols):                   # 即 INSERT
        first = None
        for c in cols:
            x = len(self.L)
            self.U.append(self.U[c]); self.D.append(c)
            self.D[self.U[c]] = x; self.U[c] = x
            self.C.append(c); self.row.append(r); self.S[c] += 1
            if first is None:
                self.L.append(x); self.R.append(x); first = x
            else:
                self.L.append(self.L[first]); self.R.append(first)
                self.R[self.L[first]] = x; self.L[first] = x

    def remove(self, c):
        L, R, U, D = self.L, self.R, self.U, self.D
        R[L[c]] = R[c]; L[R[c]] = L[c]
        i = D[c]
        while i != c:
            j = R[i]
            while j != i:
                D[U[j]] = D[j]; U[D[j]] = U[j]; self.S[self.C[j]] -= 1; j = R[j]
            i = D[i]

    def recover(self, c):                         # 与 remove 完全逆序
        L, R, U, D = self.L, self.R, self.U, self.D
        i = U[c]
        while i != c:
            j = L[i]
            while j != i:
                self.S[self.C[j]] += 1; D[U[j]] = j; U[D[j]] = j; j = L[j]
            i = U[i]
        R[L[c]] = c; L[R[c]] = c

    def dance(self, ans):
        if self.R[0] == 0: return True
        c, k = self.R[0], self.R[0]
        while k != 0:                             # 选 1 最少的列
            if self.S[k] < self.S[c]: c = k
            k = self.R[k]
        self.remove(c)
        i = self.D[c]
        while i != c:
            ans.append(self.row[i])
            j = self.R[i]
            while j != i: self.remove(self.C[j]); j = self.R[j]
            if self.dance(ans): return True
            j = self.L[i]
            while j != i: self.recover(self.C[j]); j = self.L[j]
            ans.pop(); i = self.D[i]
        self.recover(c)
        return False
```

### 3.3 DLX 建模：「决策是行，约束是列」

建模的套路是：**每个可能的决策作为一行，每条「恰好满足一次」的约束作为一列。**

#### 例题 5：数独【W3 p5、W4 p1】

| 项目 | 9×9 数独 | 4×4 数独（W4 p1 的例子） |
|---|---|---|
| 决策（行） | 在 (r, c) 填 w：$9\times9\times9=729$ 行 | 填数决策 ≤ 64 行 |
| 约束（列） | ① 第 r 行有 w；② 第 c 列有 w；③ 宫 b 有 w（由 (r,c) 算出）；④ 格 (r,c) 已填数。共 $81\times4=324$ 列 | 4 类各 16 列，共 64 列 |
| 1 的个数 | 每行 4 个，共 $729\times4=2916$ 个 | 每行 4 个 |

例如「在 (1,1) 填 3」这一行，只在 [第 1 列有 3]、[第 1 行有 3]、[第 1 宫有 3]、[(1,1) 已填] 这 4 列为 1，其余都是 0。题目已给出的数字，只建对应的那一行，或者预先选中这一行。

#### 例题 6：计分数独【W3 p5、W4 p1】

棋盘按同心环分区，从外到内每格的分值依次 ×6、×7、×8、×9、×10，要求所有合法填法中总分最高的一个。

**课堂结论：** 沿用数独的建模（≤729 行、324 列），**再在回溯过程中维护当前得分**（score maintenance during backtracking）。这时找到一个解不能立即返回，要搜完整棵树并保留最大值。

#### 例题 7：三角形拼板【W4 p2】

一个由 55 个球组成的三角形棋盘，配 12 种不同形状的拼块（笔记批注中有「8 pentominoes」「3 types」「1 type」等形状分类），允许旋转和翻转。给定一个部分完成的局面，求如何补全。

| 项目 | 数量 |
|---|---|
| 约束：格子 (i,j) 被覆盖 | 55 列 |
| 约束：拼块 p 被使用 | 12 列 |
| 合计 | **67 列** |
| 决策：拼块 P 经 r 次旋转、s 次翻转后放在 (i,j) | 上界 $12\times55\times4\times2=5280$ 行 |
| 实际可行的放法（空棋盘） | **2730** 行 |

---

## 4. 动态规划与贪心

> 本课程没有系统地讲 DP 理论。DP 主要出现在 W1 的找零问题和 W5 的背包计数中，贪心出现在 W1 Q2 和 W5 的作业调度中。下面只整理笔记里实际出现的内容。

### 4.1 例题 8：找零付款问题【W1 p1】

**题意。** 硬币面额 $D$（已排序，互不相同），钱包里的硬币多重集为 $W$，总额为 $S$。要买价格为 $P\le S$ 的商品。收银员总是用**最少枚数**的硬币找零。问应该付多少钱，才能让找零后钱包里的硬币枚数最少；有多个答案时取付款最少的那个。

**Q1（无其他限制）的课堂思路：**

- 笔记批注：钱包这一侧用 **max dp**，找零这一侧用 **min dp**。
- 找零侧：设 $dp[i]$ 为凑出金额 $i$ 所需的最少硬币数，

$$
dp[i]=\begin{cases}1, & i\in D\\ \min\limits_{j\in D,\ j\le i} dp[i-j]+1, & i\notin D\end{cases}
$$

  笔记提醒 **watch out for underflow**：$i-j$ 不能变成负数。
- 如果要输出具体用了哪些硬币，就维护一个**回溯指针**，记录 $i$ 是从 $i-j$ 转移来的。
- 笔记标注的复杂度：$O\big(\sum W\cdot(|D|+|W|)\big)$。

> 📌 **补充知识（对课堂思路的展开）**：设付款金额为 $X$。付款侧求 $g[X]$，即从钱包中**恰好**凑出 $X$ 时**最多**能用掉几枚硬币（有限硬币的 max-dp，$O(S\cdot|W|)$）。找零侧求 $dp[X-P]$（min-dp，$O(S\cdot|D|)$）。最终钱包里的枚数为 $|W|-g[X]+dp[X-P]$。枚举 $X\in[P,S]$ 取最小值即可，合起来正好是笔记写的 $O(S(|D|+|W|))$。

**Q2（保证贪心找零是最优的）的课堂思路（粉色批注）：**

1. 假设把钱包里的钱**全部付出**，收银员用贪心对 $S-P$ 找零，找回的硬币多重集记为 $B$。
2. 显然，$W\cap B$ 这部分硬币本来就不需要付出去，付出去又会被找回来。
3. 笔记结论：It turns out $\sum (W\setminus B)$ is optimal，也就是付出 $W\setminus B$ 这些硬币的总额即可。
4. 复杂度 $O(|D|+|W|)$。

> ⚠️ **存疑**：笔记对 Q2 结论只写了「It turns out … is optimal」，**没有给出证明**。它依赖「贪心找零最优」这一前提，复习时建议自己推导一遍，或者用 Q1 的 DP 对拍验证。

### 4.2 0/1 背包计数【W5 p3】

见 5.6 节「真话者与说谎者」：把每个连通分量看成一个物品，要么选其中一边，要么选另一边。用 $dp$ 统计凑出恰好 $p_1$ 个神族的方案数。

### 4.3 贪心：带截止时间的单位作业调度【W5 p1】

**题意。** $n$ 个作业，每个耗时 1，收益 $p[i]\ge0$，截止时间 $d[i]\ge1$。选一个子集 $S$ 使总收益最大，并且对任意 $t\ge1$ 满足

$$
\big|S\cap\{i: d[i]\le t\}\big|\le t .
$$

笔记中只圈出了 $d[i]$，并在页面底部画了一条时间轴和一个「指向 root」的链式小方框图，暗示用**并查集维护时间槽**。

> 📌 **补充知识（标准解法，笔记中没有写出）**：按收益从大到小排序，依次为每个作业找「$\le d[i]$ 的最晚空闲时间槽」。找到就占用这个槽，并把它的父结点指向前一个槽；找到的是 0 号槽则说明没有空位，放弃这个作业。并查集让每次查找近似 $O(1)$，总复杂度 $O(n\log n)$，主要是排序。这个贪心的正确性来自拟阵（matroid）理论。

### 4.4 贪心与 DP 的关系

| | 贪心 | 动态规划 |
|---|---|---|
| 决策方式 | 每一步做局部最优选择，不回头 | 枚举子问题的所有转移，取最优 |
| 正确性前提 | 需要证明，如交换论证或拟阵 | 最优子结构 + 无后效性 |
| 课堂例子 | W1 Q2（已知贪心找零最优）、W5 作业调度、Kruskal/Prim（W6） | W1 Q1（任意面额找零）、W5 背包计数 |
| 典型陷阱 | 面额任意时，贪心找零**不一定**最优，所以 Q1 必须用 DP | 状态和下标顺序容易写反（见 5.6 节勘误） |

---

## 5. 并查集（Disjoint Set Union）

### 5.1 基础 DSU

**1. 基本概念。** 维护若干个互不相交的集合，支持两种操作：`find(x)` 查询 x 所在集合的代表元（根），`union(x, y)` 合并两个集合。

**2. 补充实现（路径压缩 + 按大小合并）**

```python
par = list(range(n)); size = [1] * n
def find(x):
    while par[x] != x:
        par[x] = par[par[x]]       # 路径减半
        x = par[x]
    return x
def union(a, b):
    a, b = find(a), find(b)
    if a == b: return False
    if size[a] < size[b]: a, b = b, a
    par[b] = a; size[a] += size[b]
    return True
```

> 📌 **补充知识**：同时使用路径压缩和按秩（大小）合并时，单次操作的均摊复杂度为 $O(\alpha(n))$，其中 $\alpha$ 是反阿克曼函数，实际中可以看作常数。

#### 例题 9：平面点集的在线连通性【W5 p1】

给定平面上的 $N$ 个点和常数 $d$。在线支持两种操作：(i) 加入一个点 $v$，并在它与所有已加入的、距离 $\le d$ 的点之间连边；(ii) 询问 $u$、$v$ 是否连通。

**做法：** 每加入一个点，就与所有已加入的点比较距离，距离 $\le d$ 时合并。笔记标注了两种复杂度：$O(N^2+Q)$ 和 $O(QN)$。

### 5.2 带权 DSU：维护前缀和关系【W5 p1】

**题意。** 有一个未知的前缀和序列 $S[0..N]$，$S[0]=0$。在线读入 $M$ 条关系 $S[B]-S[A-1]=V$。如果这个差值能由之前已接受的关系推出，就检查是否一致，一致则接受，否则拒绝；如果推不出来，就直接接受。输出被拒绝的关系条数。

**核心定义：** 每个结点额外记录它与父结点的差值

$$
W[i]=S[i]-S[\mathrm{par}(i)] .
$$

**find（路径压缩时更新权值）：**

```text
r = find(par(i))
W[i] += W[par(i)]        # 此时 W[par(i)] 已经是相对根的值
par(i) = r               # 结果：W[i] = S[i] - S[r]
```

**query + merge(i, j, v)**，表示关系 $S[i]-S[j]=v$，其中 $i=B$，$j=A-1$：

- **情况 ① $r_i=r_j$**：同一集合中差值已经确定。若 $W[i]-W[j]\ne v$，拒绝这条关系。
- **情况 ② $r_i\ne r_j$**：令 $\mathrm{par}(r_i)=r_j$，并设置 $W[r_i]$。

> ⚠️ **勘误【W5 p1】**：笔记中合并的赋值写作 `W[i] = W[j] − W[i] − v`。按定义推导：
> $$W[r_i]=S[r_i]-S[r_j]=\big(S[i]-W[i]\big)-\big(S[j]-W[j]\big)=v-W[i]+W[j].$$
> 所以应为 **`W[r_i] = v − W[i] + W[j]`**：左边是 $r_i$ 而不是 $i$，$v$ 前面是正号。它与情况 ① 的判定式 $W[i]-W[j]=v$ 是一致的。这一修正已经用随机数据验证过（关系全部自洽时拒绝数为 0）。

**补充实现：**

```python
par = list(range(N + 1)); W = [0] * (N + 1)
def find(x):
    if par[x] == x: return x
    r = find(par[x])
    W[x] += W[par[x]]
    par[x] = r
    return r

rejected = 0
for A, B, V in relations:
    i, j = B, A - 1
    ri, rj = find(i), find(j)
    if ri == rj:
        if W[i] - W[j] != V: rejected += 1
    else:
        par[ri] = rj
        W[ri] = V - W[i] + W[j]
```

### 5.3 关系 DSU（种类并查集）

带权 DSU 的一个特例：权值只表示「与根**相同**还是**不同**」，可以用模 2 的权值来记录。见 5.6 节。

### 5.4 离线删边：时间倒流【W5 p2】

**题意。** 无向图中每个顶点有权值 $(p[i],-i)$。离线支持两种操作：(i) 删除边 $uv$；(ii) 对顶点 $u$，在它所在的连通块中找出满足 $p[v]>p[u]$ 且 $(p[v],-v)$ 最大的顶点，没有则返回 -1。

**课堂思路：** DSU 不支持删除，但支持合并。所以先把所有操作读进来，从最终状态出发，**倒序处理**：每遇到一个删边操作就把这条边加回图中，查询照常做，最后把答案倒序输出。DSU 的每个根维护集合内 $(p,-v)$ 的最大值。复杂度 $O(V+E+Q)$，再乘上 $\alpha$ 因子。

### 5.5 DSU 维护时间槽

见 4.3 节的带截止时间作业调度。

### 5.6 例题 10：真话者与说谎者【W5 p2–p3】

**题意。** 岛上有 $p_1$ 个神族（永远说真话）和 $p_2$ 个魔族（永远说谎）。给出若干条陈述「$x_i$ 说 $y_i$ 是神族（yes）或不是（no）」。原题问能否唯一确定所有神族成员；笔记把问题改成了「**一共有多少种分配方式**」。

**关键转化（红笔批注）：**

- yes ⇔ $x_i$ 和 $y_i$ **同类**。说真话的人说对方是真话者，对方确实是；说谎的人说对方是真话者，对方其实是说谎者。两种情况下两人都同类。
- no ⇔ $x_i$ 和 $y_i$ **不同类**。

**步骤：**

1. 用关系 DSU 维护每个人与所在连通块的根是同类还是异类。
2. 每个连通块被分成两组，大小记为 $(c_0, c_1)$。整个块的选择只有两种：$c_0$ 一组是神族，或者 $c_1$ 一组是神族。笔记示例中，块 {2,3} 和块 {1,4} 内都是一个 D、一个 L。
3. **0/1 背包计数**：设 $dp[i][j]$ 为前 $i$ 个连通块中恰好选出 $j$ 个神族的方案数，

$$
dp[i][j]=\big[c_0\le j\big]\,dp[i-1][j-c_0]+\big[c_1\le j\big]\,dp[i-1][j-c_1].
$$

4. 若 $dp[\#\text{components}][p_1]=1$，则分配唯一，可以通过回溯 DP 表还原出所有神族成员。

> ⚠️ **勘误【W5 p3】**：笔记的答案写作 `dp[p1][#components] = 1`，与状态定义 $dp[i][j]$（$i$ 为连通块编号，$j$ 为人数）的下标顺序相反。应为 $dp[\#\text{components}][p_1]=1$。

---

## 6. 最短路径

### 6.1 松弛操作（Relaxation）【W4 p4】

三种最短路算法都建立在**松弛**之上。对边 $u\to v$：

$$
d[v]\leftarrow\min\big(d[v],\ d[u]+w(u,v)\big).
$$

在 Dijkstra 中，松弛之后还要执行 `pq.decrease_key(v, d[v])`。

### 6.2 三种算法（笔记原伪代码）【W4 p4】

```text
Procedure Dij(s, t):                    -- O((V+E) log V)
  pq <- new PQ
  for all v: d[v] <- infty; pq.add(v, d[v])
  d[s] <- 0; pq.decrease_key(s, 0)
  while pq non-empty:
    u <- pq.pop()
    for each v in N(u): relax v in pq
  return d[t]

Procedure Bellman-Ford(s, t):           -- O(VE)
  for all v: d[v] <- infty
  d[s] <- 0
  repeat |V| - 1 times:
    for each edge (u, v): relax u -> v
  return d[t]

Procedure FloydWarshall():
  for w:            -- 中转点必须放在最外层
    for u:
      for v:
        d[u][v] = min(d[u][v], d[u][w] + d[w][v])
```

> ⚠️ **小笔误**：Dijkstra 伪代码中的 `while q non-empty` 应为 `while pq non-empty`。

**补充实现（Python 没有 decrease_key，常用「懒删除」代替）：**

```python
import heapq
def dijkstra(n, adj, s):
    dist = [float('inf')] * (n + 1); dist[s] = 0
    h = [(0, s)]
    while h:
        du, u = heapq.heappop(h)
        if du > dist[u]: continue          # 过期的堆元素，直接丢弃
        for v, w in adj[u]:
            if du + w < dist[v]:
                dist[v] = du + w
                heapq.heappush(h, (dist[v], v))
    return dist
```

### 6.3 对比

| 算法 | 问题类型 | 复杂度 | 负权边 | 说明 |
|---|---|---|---|---|
| Dijkstra | 单源 | $O((V+E)\log V)$（笔记） | ❌ 不支持 | 每次取出 $d$ 最小的点，它的距离就确定了 |
| Bellman-Ford | 单源 | $O(VE)$（笔记） | ✅ 支持 | 最短路最多 $V-1$ 条边，所以松弛 $V-1$ 轮即可 |
| Floyd-Warshall | 全源 | 笔记未写，**补充：$O(V^3)$** | ✅ 支持（无负环） | 本质是 DP：只允许经过前 $w$ 个点中转 |

> 📌 **补充知识**：Bellman-Ford 跑完 $V-1$ 轮后，如果还能继续松弛，说明图中存在负环。Floyd 的中转点 $w$ 必须放在最外层循环，因为它是 DP 的阶段。

### 6.4 例题 11：回牛棚【W4 p3】

$N\le1000$ 个地标，$T\le2000$ 条**无向**边，边权在 1–100 之间，求地标 $N$ 到地标 1 的最短距离。这是 Dijkstra 的直接应用，笔记在这一页列出了三种算法名，后一页给出了伪代码。

### 6.5 例题 12：邀请卡（正图 + 反图）【W4 p5–p6】

**题意。** 有向图，$P,Q\le10^6$。每个志愿者早上从 1 号站（CCS）出发到自己负责的站，晚上再回到 CCS。求所有人往返的总费用最小值。

**关键技巧：**

- 去程：从 1 出发的单源最短路 $\sum_v d_{\to}(1,v)$。
- 回程：所有点到 1 的最短路。**把所有边反向**后，再从 1 出发跑一次单源最短路即可得到。
- 答案 $=\sum_v d(1,v)+\sum_v d_{\text{rev}}(1,v)$。

**样例验证（第二组）。** 笔记用粉色标出各点往返距离：0、65、80、65，求和为 **210**，与样例输出一致（已运行验证）。数据规模达 $10^6$，所以必须用堆优化的 Dijkstra。

---

## 7. 生成树：MST 与最小树形图

### 7.1 最小生成树的定义【W6 p3】

- **生成树**：连通无向图 $G=(V,E)$ 的一个子图 $T=(V',E')$，满足 $V'=V$，并且 $T$ 连通、无环。
- **最小生成树（MST）**：边权和最小的生成树。

### 7.2 Kruskal 与 Prim【W6 p1】

| | Kruskal | Prim |
|---|---|---|
| 课堂描述 | 把边按权值**升序排序**；依次考察每条边 $uv$，若 $u$、$v$ 已在同一连通块则跳过，否则合并并更新 DSU | 用 1 个顶点初始化 $T$，反复加入连接 $u\in T$ 与 $v\notin T$ 的最小边 |
| 依赖 | 排序 + **并查集**（第 5 章） | 与 Dijkstra 结构几乎相同，只是 key 换成「到树的最短边」 |
| 复杂度（补充） | $O(E\log E)$ | 朴素实现 $O(V^2)$，适合稠密图 / 完全图；堆优化 $O(E\log V)$ |

**例题 13：Agri-Net【W6 p1】。** 给出 $N\le100$ 个农场之间的距离矩阵，求 MST。样例的 4×4 矩阵答案为 **28**，即 4+8+16（已运行验证）。

### 7.3 建图技巧：隐式完全图

#### 例题 14：卡车历史【W6 p1–p2】

每种卡车类型用长度为 7 的字符串编码，两种类型的距离是对应位置不同的字符数（Hamming 距离），$N\le2000$。要求一棵「派生树」使 $\sum d$ 最小，输出 $1/\sum d$。这就是完全图上的 MST，样例答案为 1/3。

笔记批注：

- **Fact**：$d(u,v)\le d(u,w)+d(w,v)$，即三角不等式。
- 手绘对比了两种生成树：「$8+1+1+2$ → $7+O(N^2)$」与「$7+2+1+1$ → $7+O(N)$」。
- 结论：**Answer: some star graph. $O(N^2)$ to test all.**

> ⚠️ **存疑【W6 p2】**：「最优解一定是某个星形图」这一结论**不成立**。反例：`aaaaaaa, baaaaaa, bbaaaaa, bbbaaaa`。MST 是一条链，总权为 **3**；而以任何一点为中心的星形图，总权最小为 **4**（已运行验证）。笔记的第三个样例（第 1 个串与其余各串距离为 7，其余串两两距离为 2）的最优解恰好是星形，可能因此得出了这个结论。**建议人工确认这条批注的原意。** 标准做法是：$N\le2000$ 的完全图用**朴素 Prim，$O(N^2)$**，不必显式建出约 $2\times10^6$ 条边。

#### 例题 15：空间站【W6 p2–p3】

每个舱是三维空间中的一个球 $(x,y,z,r)$。相交或相切的球之间可以直接通行，否则需要建走廊，代价等于两球表面之间的最短距离。笔记给出边权公式：

$$
d\big((x_1,y_1,z_1,r_1),(x_2,y_2,z_2,r_2)\big)=\max\Big(0,\ \sqrt{(x_1-x_2)^2+(y_1-y_2)^2+(z_1-z_2)^2}-r_1-r_2\Big).
$$

用这个公式建出完全图，再求 MST。相交的球边权为 0，相当于自动连通。

### 7.4 次小生成树与 MST 唯一性【W6 p3】

**题意。** 判断一个连通无向图的 MST 是否唯一。

**关键事实（Fact）。** 从 MST 出发，**只交换一条边**就能得到一棵（非严格的）次小生成树。

**证明梗概（笔记）。** 假设需要交换两条边才能得到次小 MST，那么只做第一次交换得到的生成树会更好，与「次小」矛盾。

**算法：**

1. 求出 MST，$O(E\log V)$。
2. 对每条不在 MST 中的边 $uv$：
   1. MST 加上 $uv$ 会形成一个环；
   2. 删去环上（MST 中）权值最大且**与 $uv$ 权值不同**（$w(e)\ne w(uv)$）的边 $e$；
   3. 得到另一棵生成树。
3. 次小 MST 是第 2 步得到的所有生成树中最好的一棵。MST 唯一，当且仅当不存在某条非树边 $uv$，使树上 $u$-$v$ 路径的最大边权等于 $w(uv)$。

**如何快速求「树上 $u$-$v$ 路径的最大边」：** 笔记标注用 **binary lifting LCA**（倍增 LCA）。预处理 $O(V\log V)$，单次查询 $O(\log V)$，总复杂度 $O(E\log V)$。

> 📌 **补充知识**：倍增时，$up[k][v]$ 记录 $v$ 的第 $2^k$ 个祖先，$mx[k][v]$ 记录这段路径上的最大边权，转移为 $mx[k][v]=\max(mx[k-1][v],\ mx[k-1][up[k-1][v]])$。查询时先把 $u$、$v$ 跳到同一深度，再一起向上跳，沿途取最大值。

### 7.5 MST + 路径最大边：免费边比值【W8 p1】

**题意。** 平面上 $n<1000$ 个点，点 $i$ 有价值 $p_i$。建一棵以欧氏距离为边权的生成树，选其中一条树边 $(u,v)$ 免费。设 $A=p_u+p_v$，$B$ 为其余 $n-2$ 条边的总长，求 $A/B$ 的最大值。

**课堂思路：**

- 关键问题：**必须包含某条边 $(u,v)$ 的最小生成树**（不计这条边自身的权值）能多快求出？能否做到每条边 $O(1)$？
  - 若 $uv\in$ MST：$B=\text{MST}-w(uv)$。
  - 否则：MST 加上 $uv$ 后形成环，去掉 $u$-$v$ 路径上的**最大边**，$B=\text{MST}-\text{maxedge}(u,v)$。
- 「maxedge」对所有点对用 DFS/BFS 预处理，复杂度 $O(V^2)$，之后每次查询 $O(1)$。笔记批注「√ DFS/BFS precomp」。
- 枚举所有 $O(n^2)$ 条边，计算 $A/B$ 取最大。

### 7.6 最小树形图（Minimum Arborescence）【W8 p1–p4】

**1. 定义。** 有向图中的「生成树」叫做 **spanning arborescence**：一棵有向的有根树，所有边都从根指向外。最小树形图（MSA）就是边权和最小的 arborescence。

**2. 朱刘算法（Chu–Liu / Edmonds）**，笔记标注复杂度 $O(mn)$，用于 $n\le100$、$m\le10^4$、根为 1 的情形：

```mermaid
flowchart TD
    A["① 每个 v ≠ root 选最便宜的入边 x_v → v"] --> N{"有点没有入边？"}
    N -- "是" --> X["无解"]
    N -- "否" --> B{"② 这些边构成环吗？"}
    B -- "无环" --> OK["这些边就是最小树形图"]
    B -- "有环 C" --> C["③ 把环 C 缩成超级点 c；<br/>每条进入环的边 a→b：<br/>w(a→c) = w(a→b) − w(x_b→b)"]
    C --> D["④ 在缩点后的图上递归"]
    D --> A
```

**为什么第 ② 步无环就完成了？** 笔记列出三点：

- (a) 一共选了 $|V|-1$ 条边且无环，所以整个图只有一个（弱）连通分量，形状像一棵树；
- (b) 每个 $v\ne r$ 恰好有一条入边，所以它是一个 arborescence；
- (c) 每个点选的都是最便宜的入边，所以它是最小的。

笔记中先写了「#E = #V−1 ⇒ 1 个树分量 + 若干带环分量」，后来划掉，改成了上面的 (a)(b)(c)。

**修改边权的直观含义：** 选中 $a\to b$ 进入环，意味着要放弃环内原来的入边 $x_b\to b$。所以真正增加的代价是两者的差值 $w(a\to b)-w(x_b\to b)$。

**笔记中的例子【W8 p2】。** 根 $r$，边 $r\to a=5$，$r\to b=6$，$a\to b=1$，$b\to a=2$。

1. 最小入边：$a$ 选 $b\to a$（2），$b$ 选 $a\to b$（1），形成环。
2. 缩点为 $c$：$w(r\to c)$ 经由 $a$ 为 $5-2=3$，经由 $b$ 为 $6-1=5$，取 3。
3. 结果：加入 $r\to a$，丢弃 $x_a\to a$（即 $b\to a$），最终选 $r\to a$（5）和 $a\to b$（1），总权 **6**（补充实现运行结果一致）。

**补充实现（$O(nm)$）：**

```python
INF = float('inf')
def zhuliu(n, root, edges):            # edges: [(u, v, w)]，顶点编号 0..n-1
    res = 0
    while True:
        inw = [INF] * n; pre = [-1] * n
        for u, v, w in edges:                         # ① 每个点的最小入边
            if u != v and w < inw[v]: inw[v] = w; pre[v] = u
        if any(v != root and inw[v] == INF for v in range(n)):
            return None                               # 有点不可达，无解
        inw[root] = 0; cnt = 0
        idx = [-1] * n; vis = [-1] * n
        for v in range(n):                            # ② 找环
            res += inw[v]; x = v
            while vis[x] != v and idx[x] == -1 and x != root:
                vis[x] = v; x = pre[x]
            if x != root and idx[x] == -1:            # 找到一个新环，给环上的点编号
                y = pre[x]
                while y != x: idx[y] = cnt; y = pre[y]
                idx[x] = cnt; cnt += 1
        if cnt == 0: return res                       # 无环，结束
        for v in range(n):
            if idx[v] == -1: idx[v] = cnt; cnt += 1
        edges = [(idx[u], idx[v], w - inw[v])         # ③ 缩点并修改边权
                 for u, v, w in edges if idx[u] != idx[v]]
        n, root = cnt, idx[root]                      # ④ 递归（这里写成循环）
```

### 7.7 虚拟源点 / 虚拟根技巧【W8 p3–p4】

#### 例题 16：打井引水【W8 p3】

$n\le1000$ 户人家，位于 $(x,y,z)$。第 $i$ 户可以自己打井，花费 $X\cdot z_i$；也可以通过允许的有向渠道 $j\to i$ 从第 $j$ 户引水，花费 $Y\cdot\text{taxicab}(i,j)$，若 $z_i>z_j$ 还需额外花 $Z$ 装水泵。求让每户都有水的最小总花费。

**课堂思路：** 一开始的想法是两步：① 选哪些户作为水源；② 选边使水源能到达所有户。随后被划掉，改成「**只做第 ② 步就够了**」：

- 新建一个虚拟的**真正水源**（TRUE WATER SOURCE），向每户 $i$ 连一条权值为 $X\cdot z_i$ 的边，表示打井。
- 以这个虚拟点为根求**最小树形图**即可。

#### 例题 17：根不确定的最小树形图【W8 p3–p4】

有向图，$n\le1000$，$m\le10^4$，可以任选根。求最小树形图的代价和所选的根；无解时输出 "impossible"。笔记把题目中「相同时取最小编号」划掉，改为「output any valid answer on ties」。

**技巧：**

1. 新建一个虚拟根，向每个点连一条权值为 $S$ 的边，$S$ 要「足够大」。
2. 以虚拟根求最小树形图。如果 $S$ 足够大，任何合法的解都**只会用到一条**虚拟边（笔记批注：We cannot use two red edges!）。这条虚拟边指向的点就是真正的根。
3. 怎样算「足够大」：

$$
S=\Big(\sum_v \text{largest in-edge}(v)\Big)+1 ,
$$

   这是任何 MSA 可能达到的上界。另一种常见选择是 $S=\sum w+1$。

4. 若原图存在 MSA，则结果为 $S+w(\text{MSA})<2S$。**结果 $\ge 2S$ 时，说明至少用了两条虚拟边，输出 "impossible"。**

### 7.8 MST 计数【W8 p4】

**题意。** 无向带权图，$n\le100$，$m\le1000$，求最小生成树的个数对 $p$ 取模，$p\le10^9$ **不一定是质数**。

笔记**只写了复杂度** $O(M\log M+N^3\log P)$。

> 📌 **补充知识（笔记中没有展开）**：标准做法是把边按权值分组。所有 MST 中，每种权值的边数相同，而且做完小于某个权值的边之后，连通性也相同。对每一组边，把之前已经连通的块缩成点，用**矩阵树定理**（Kirchhoff，生成树个数等于拉普拉斯矩阵任一余子式的行列式）求出这一组的方案数，再把各组相乘。由于模数不一定是质数，不能用逆元，行列式要用**辗转相除式的高斯消元**计算，这就是 $N^3\log P$ 的来源。

---

## 8. 线段树（Segment Tree）

### 8.1 基本结构与适用条件【W7 p1】

**1. 结构。** 一棵二叉树，每个结点管理一个区间 $[L..R]$，左右儿子分别管理 $[L..mid]$ 和 $[mid+1..R]$，层数为 $O(\log n)$。笔记以数组 `[1,1,3,5,6,8,1,5]` 为例，画出了每个结点的区间和，并演示了查询 $[3..7]$ 如何拆成 $[3..4]$、$[5..6]$、$[7..7]$。

**2. 结点上维护的信息必须满足（笔记）：**

1. **封闭性（Closure）**：两个子区间的信息合并后，仍然是同一种信息。
2. **结合律（Associativity）**：$(a\cdot b)\cdot c=a\cdot(b\cdot c)$。
3. **单位元（Identity）**：可选，用于表示空区间。

满足这些条件的例子有求和、最大值、最小值，以及 8.4 节的最长前缀 / 后缀组合。

**3. 复杂度（笔记）。** 单点修改 $O(\log n)$，区间查询 $O(\log n)$，建树笔记写作 $O(n\log n)$。

> 📌 **补充说明**：自底向上递归建树只需要 $O(n)$，因为一共只有大约 $2n$ 个结点。如果逐个元素做单点插入来建树，才是 $O(n\log n)$。

**4. 基础题【W7 p1】**

- $n\le5\times10^4$：单点加，区间求和。
- $n\le2\times10^5$：单点赋值，区间最大值。

### 8.2 区间修改与懒标记（Lazy Propagation）【W7 p1】

**题意。** $n\le10^5$，区间 $[l,r]$ 每个数加 $c$，查询区间和，需要 64 位整数。

**思路（笔记图示）。** 给 $[3..7]$ 加 2 时，修改**不下传到叶子**，而是在完全被覆盖的结点（$[3..4]$、$[5..6]$、$[7..7]$）上**打上 +2 的标记**，同时立即更新这些结点的区间和，例如 $[3..4]$ 的和从 8 变为 12。以后访问到这些结点的子结点时，再把标记下传（propagation），每次下传 $O(1)$。所以区间修改也只需 $O(\log n)$。

**补充实现（区间加、区间求和）：**

```python
class SegTree:
    def __init__(self, a):
        self.n = len(a); self.s = [0] * (4 * self.n); self.z = [0] * (4 * self.n)
        self._build(1, 0, self.n - 1, a)
    def _build(self, o, l, r, a):
        if l == r: self.s[o] = a[l]; return
        m = (l + r) // 2
        self._build(2*o, l, m, a); self._build(2*o+1, m+1, r, a)
        self.s[o] = self.s[2*o] + self.s[2*o+1]
    def _apply(self, o, l, r, c):          # 给结点 o 打上 +c 标记
        self.s[o] += c * (r - l + 1); self.z[o] += c
    def _push(self, o, l, r):              # 把标记下传给两个儿子
        if self.z[o]:
            m = (l + r) // 2
            self._apply(2*o, l, m, self.z[o]); self._apply(2*o+1, m+1, r, self.z[o])
            self.z[o] = 0
    def add(self, ql, qr, c, o=1, l=0, r=None):
        if r is None: r = self.n - 1
        if qr < l or r < ql: return
        if ql <= l and r <= qr: self._apply(o, l, r, c); return
        self._push(o, l, r); m = (l + r) // 2
        self.add(ql, qr, c, 2*o, l, m); self.add(ql, qr, c, 2*o+1, m+1, r)
        self.s[o] = self.s[2*o] + self.s[2*o+1]
    def query(self, ql, qr, o=1, l=0, r=None):
        if r is None: r = self.n - 1
        if qr < l or r < ql: return 0
        if ql <= l and r <= qr: return self.s[o]
        self._push(o, l, r); m = (l + r) // 2
        return self.query(ql, qr, 2*o, l, m) + self.query(ql, qr, 2*o+1, m+1, r)
```

用笔记中的数组验证：`[1,1,3,5,6,8,1,5]` 中第 3–7 个数（下标 2–6）的和为 23；整体加 2 之后为 33。

### 8.3 例题 18：区间开方【W7 p2】

**题意。** $n\le10^5$ 个正整数，总和 $<2^{63}$。操作为把 $a[l..r]$ 中每个数替换成 $\lfloor\sqrt{a_i}\rfloor$，以及查询区间和。注意输入可能给出 $l>r$，需要先交换。

**关键剪枝：** 如果一个结点的**区间长度等于区间和**，说明区间内每个数都是 1，再开方不会有任何变化，**直接跳过**。其余情况暴力递归到叶子。

> 📌 **补充知识**：$2^{63}$ 以内的数，最多开方约 6 次就会变成 1。所以每个元素最多被暴力修改常数次，总复杂度约为 $O(6\,n\log n+q\log n)$。
>
> ⚠️ **存疑**：笔记中这道题的复杂度批注字迹较潦草，大致是「$\alpha(O(\frac{n}{q}\log n))$」，含义不明确，以上面的补充分析为准。

### 8.4 例题 19：村庄摧毁与恢复【W7 p2–p3】

**题意。** $n$ 个村庄排成一行。支持三种操作：摧毁村庄 $x$；恢复最近一次被摧毁的村庄（用**栈**记录摧毁顺序）；查询包含 $x$ 的最长连续完好段的长度，$x$ 已被摧毁时输出 0。

**做法一（笔记）：** 每个结点 $[L..R]$ 维护**最长完好前缀**和**最长完好后缀**。

- 合并：$\text{prefix}=L.\text{prefix}+\begin{cases}R.\text{prefix}, & L\text{ 整段完好}\\0, & \text{否则}\end{cases}$，后缀对称处理。
- 操作 1：几乎是平凡的，修改叶子后向上更新（toggle, then propagate up）。操作 2 是操作 1 的逆操作。
- 操作 3：$\text{prefix of }[x..]+\text{suffix of }[..x]-1$，因为 $x$ 本身被前缀和后缀各算了一次。

**做法二（笔记 p3）：** 答案 $=$（$\ge x$ 的第一个被摧毁村庄的位置）$-$（$\le x$ 的最后一个被摧毁村庄的位置）$-1$。这就变成了 min/max 查询：维护被摧毁位置的最小值和最大值即可。

### 8.5 例题 20：插花（线段树上二分）【W7 p3】

**题意。** 有 $n$ 个花瓶（$0..n-1$），初始都为空。操作 1：给定 $A$ 和 $F$，从位置 $A$ 起向右，逐个往空花瓶里插花，直到 $F$ 朵用完或没有花瓶为止，输出第一个和最后一个插花的位置；一朵都插不进去时输出失败。操作 2：清空 $[A..B]$ 并输出清掉了多少朵花。

**思路：**

- 线段树维护 0/1 数组的区间和，即区间内空瓶的个数。
- 操作 2：清掉的花数 $=(B-A+1)-\text{空瓶数}(A..B)$，然后把 $[A..B]$ 区间赋值为空（区间赋值需要懒标记）。
- 操作 1：设 $E$ 为 $[A..]$ 中的空瓶数。若 $E=0$ 则失败；否则要填的是从 $A$ 往后第 1 个到第 $\min(F,E)$ 个空瓶。
- **把「$\ge A$ 的第 $k$ 个空瓶」转成「全局第 $k'$ 个空瓶」**：$k'=k+(\text{$A$ 之前的空瓶数})$。
- **线段树上二分（walking down a segtree）**：从根出发，如果左儿子中空瓶数 $\ge k$ 就往左走；否则 $k$ 减去左儿子的空瓶数，往右走。复杂度 $O(\log n)$。

### 8.6 例题 21：DFS 序把子树变成区间【W7 p4】

**题意。** 一棵 $n\le5\times10^4$ 的有根树（笔记批注：need not be binary，不一定是二叉树）。操作 1：把任务 $y$ 分配给 $x$，$x$ 的整棵子树都改做 $y$，覆盖之前的分配。操作 2：查询 $x$ 当前的任务，没有则输出 -1。

**关键：DFS order turns subtrees into intervals.** 按 DFS 访问顺序编号，记录进入时间 $in[x]$ 和离开时间 $out[x]$。$x$ 的子树恰好对应连续区间 $[in[x],out[x]]$，于是问题变成「区间赋值 + 单点查询」的线段树。

### 8.7 例题 22：贴海报（离散化陷阱）【W7 p4】

**题意。** 墙长 $10^7$，依次贴 $n\le10^4$ 张海报，第 $i$ 张覆盖 $[l_i,r_i]$。问最后有多少张海报至少还露出一部分。

坐标范围太大，需要先**离散化**。笔记指出了一个经典陷阱：

- 例子 $[1,10]$、$[1,4]$、$[6,10]$：直接离散化后，1、4、6、10 变成相邻的 1、2、3、4，原来 5 这个位置消失了，第一张海报会被误判为完全被覆盖。
- **修正（Fix）**：如果两个相邻坐标相差 $\ge2$，就在它们之间**插入一个哑点**，以保留中间的空隙。

离散化之后，按顺序做区间赋值，最后统计还能看到多少种不同的颜色即可。

### 8.8 例题 23：加 / 乘 / 赋值与幂和（仿射变换懒标记）【W7 p4】

**题意。** $n\le10^5$ 个数，初始全为 0。区间操作有：① 加 $c$；② 乘 $c$；③ 赋值为 $c$；④ 查询 $\sum a_i^p$，$p\in\{1,2,3\}$，结果模 10007。

**课堂思路：**

1. **三种修改都是仿射变换** $x\mapsto ax+b$：
   - 加 $c$：$x\mapsto 1\cdot x+c$
   - 乘 $c$：$x\mapsto c\cdot x+0$
   - 赋值为 $c$：$x\mapsto 0\cdot x+c$
2. 懒标记能用的两个条件（笔记）：
   - **分配律（Distributivity）**：$(a+b)\cdot c=a\cdot c+b\cdot c$。这里「$+$」指线段树上两个子区间信息的合并，「$\cdot c$」指对区间施加修改 $c$。也就是说，修改可以分别作用在两个子区间上再合并。
   - **可复合（Composability）**：两次修改 $c_1$、$c_2$ 可以在 $O(1)$ 内合并成一次修改 $c_3$，满足 $(a\cdot c_1)\cdot c_2=a\cdot c_3$。仿射变换显然可以复合：$a_2(a_1x+b_1)+b_2=(a_2a_1)x+(a_2b_1+b_2)$。
3. **幂和的维护：二项式定理。** 每个结点维护 $s_1=\sum x$，$s_2=\sum x^2$，$s_3=\sum x^3$。施加 $x\mapsto ax+b$ 后，由

$$
(ax+b)^3=a^3x^3+3a^2b\,x^2+3ab^2\,x+b^3
$$

   可以 $O(1)$ 更新（注意更新顺序：先算 $s_3$，再算 $s_2$，最后算 $s_1$，各自使用旧值）：

$$
\begin{aligned}
s_3' &= a^3 s_3 + 3a^2b\, s_2 + 3ab^2\, s_1 + b^3\,len\\
s_2' &= a^2 s_2 + 2ab\, s_1 + b^2\,len\\
s_1' &= a\, s_1 + b\,len
\end{aligned}
$$

> 📌 **补充说明**：笔记中手写的展开式最后一项写成了 $b^3x^3$，应为常数项 $b^3$。对区间求和时，常数项要乘以区间长度 $len$。

### 8.9 线段树例题总览

| 例题 | 结点维护的信息 | 修改方式 | 关键技巧 |
|---|---|---|---|
| 单点加，区间和 | sum | 单点 | 基础 |
| 单点赋值，区间最大 | max | 单点 | 基础 |
| 区间加，区间和 | sum + 加法标记 | 区间 | 懒标记 |
| 区间开方 | sum | 暴力到叶子 | 长度 = 和时剪枝 |
| 村庄摧毁 | 最长前缀 / 后缀（或 min/max） | 单点 | 前后缀合并；栈 |
| 插花 | 空瓶数 + 赋值标记 | 区间赋值 | 线段树上二分找第 k 个 |
| 树上任务 | 任务编号 + 赋值标记 | 区间赋值 | DFS 序 |
| 贴海报 | 颜色 + 赋值标记 | 区间赋值 | 离散化时插入哑点 |
| 加 / 乘 / 赋值，幂和 | $s_1,s_2,s_3$ + 仿射标记 $(a,b)$ | 区间 | 仿射复合；二项式定理 |

---

## 9. 图的连通性：Tarjan 求桥与边双连通分量

### 9.1 DFS 时间戳与 low 值【W9 p1】

**定义（笔记，针对无向图）：**

- $ord[u]$（也写作 $tin$）：DFS 第一次访问 $u$ 的时刻。
- $low[u]$：初始为 $ord[u]$，之后按如下规则更新：
  - DFS 进入树边 $u\to v$ 后：$low[u]\leftarrow\min(low[u],low[v])$；
  - 遇到非父边的回边 $u\to w$：$low[u]\leftarrow\min(low[u],ord[w])$。

  等价的写法是

$$
low[u]=\min\big(ord[u],\ \{ord[w]\ :\ x\to w\text{ 是回边，}x\text{ 在 }u\text{ 的子树中}\}\big),
$$

  即**从 $u$ 的子树出发、只经过一条回边，能到达的最早的顶点**。

**DFS 树中的边分类（笔记）：**

| 边类型 | 含义 |
|---|---|
| 回边（back edge） | $u\to w$，$w$ 是 $u$ 的祖先，$t_u>t_w$ |
| 前向边（forward edge） | 指向子树中非儿子的后代 |
| 横叉边（cross edge） | 指向既不是祖先也不是后代的点。笔记：在标准的（无向图）DFS 中**不可能出现** |

> 📌 **补充知识**：在无向图中，前向边与回边是同一条边从两端看到的结果，所以只需要处理回边。

### 9.2 桥的判定

$$
\boxed{\ u\to v\ \text{（树边）是桥}\iff low[v]>ord[u]\ }
$$

直观理解：$v$ 的子树不经过 $u\to v$ 这条边，就无法回到 $u$ 或 $u$ 的祖先。

### 9.3 课堂模板（伪代码）【W9 p1】

```text
# 图中每条边 i 拆成两个半边：arc 2i 和 arc 2i+1，分开存储
dfs(u, from_e):
    ord[u] = low[u] = ++timer
    for each arc e = u -> v:
        if e == (from_e ^ 1): continue             # 只跳过来时的那条半边（不是跳过父顶点）
        if not ord[v]:
            dfs(v, e); low[u] = min(low[u], low[v])
            if low[v] > ord[u]: mark edge e/2 as a bridge
        else:
            low[u] = min(low[u], ord[v])           # 回边
    if low[u] == ord[u]: pop stack down to u       # 弹出的点构成一个边双连通分量（2-edge CC）
```

**为什么要用 `e ^ 1` 跳过来时的边，而不是跳过父顶点？** 笔记画了一个例子：半边 66 和 67 互为反向（$66\oplus1=67$，$67\oplus1=66$）。如果 $u$、$v$ 之间有**重边**，只跳过来时那一条半边，另一条平行边仍然会被当作回边处理，所以重边不会被误判为桥。如果跳过父顶点，两条平行边都会被跳过，就会出错。

**补充实现（Python，已验证：三角形加一条尾边时只有尾边是桥；两点之间的重边不是桥）：**

```python
import sys
sys.setrecursionlimit(1 << 20)
def find_bridges(n, edges):
    adj = [[] for _ in range(n)]
    for i, (a, b) in enumerate(edges):
        adj[a].append((b, 2 * i)); adj[b].append((a, 2 * i + 1))
    ord_ = [0] * n; low = [0] * n; timer = [0]; bridges = []
    def dfs(u, from_e):
        timer[0] += 1; ord_[u] = low[u] = timer[0]
        for v, e in adj[u]:
            if e == (from_e ^ 1): continue
            if not ord_[v]:
                dfs(v, e); low[u] = min(low[u], low[v])
                if low[v] > ord_[u]: bridges.append(e // 2)
            else:
                low[u] = min(low[u], ord_[v])
    for s in range(n):
        if not ord_[s]: dfs(s, -1)
    return bridges
```

复杂度 $O(V+E)$【W9 p1】。

### 9.4 例题 24：最小代价炸桥【W9 p1】

**题意。** 无向多重图，边权 $w\ge0$。恰好删掉一条边使图不连通，删边 $e$ 的代价为 $\max(w[e],1)$。求最小代价。图本来就不连通时输出 0；删哪条边都不行（没有桥）时输出 -1。

**做法（笔记：Run Tarjan，$O(V+E)$）：** 先判断图是否连通，不连通输出 0。否则用 Tarjan 求出所有桥，答案为桥中 $\max(w,1)$ 的最小值；没有桥输出 -1。$\max(w,1)$ 的含义是，边权为 0 的桥也至少要派一个人去炸。

### 9.5 例题 25：加最少的边使图边双连通【W9 p2】

**题意。** 连通无向图（$n\le5000$，$m\le10^4$，可能有重边）。最少加几条边，才能使任意两点之间都有两条边不相交的路径？

**思路：**

1. 求出所有边双连通分量，**缩点**。由于桥不在任何环上，缩点后得到一棵树（桥树）。
2. 设这棵树的**叶子数**为 $L$。每加一条边最多消掉两个叶子，所以答案为

$$
\left\lceil \frac{L}{2}\right\rceil=\frac{L+1}{2}\quad\text{（整数除法）}.
$$

**构造的直观理解（笔记）：** 把叶子按 DFS 序排成一行，然后配对，要求**任意一个连续的真子区间 $I$ 中，都至少有一个点与区间外的点配对**。这样每条树边都至少被一条新边跨过，从而不再是桥。

### 9.6 例题 26：加一条边使桥最少【W9 p2】

**题意。** 连通无向多重图（$n\le2\times10^5$，$m\le10^6$），加**一条**边，使剩下的桥尽量少，输出这个最小值。

**思路：** 新边会让桥树上两端点之间路径上的所有桥都不再是桥。所以要选桥树中**最长的路径**，即树的直径：

$$
\text{答案}=|\text{桥树的边数}|-|\text{直径的边数}|.
$$

### 9.7 树的直径：两次 DFS【W9 p2】

直径定义为 $\max d(u,v)$。

1. 从任意一点出发 DFS，找到最远的点，它就是直径的一个端点；
2. 以这个端点为根再做一次 DFS，找到的最远点是直径的另一个端点，两者之间的距离就是直径长度。

```python
def farthest(adj, s):                 # 补充实现：非递归 DFS，求最远点及其距离
    dist = {s: 0}; stack = [s]
    while stack:
        u = stack.pop()
        for v in adj[u]:
            if v not in dist:
                dist[v] = dist[u] + 1; stack.append(v)
    x = max(dist, key=dist.get)
    return x, dist[x]

a, _ = farthest(adj, any_vertex)
b, diameter = farthest(adj, a)
```

> 📌 **补充知识**：两次 DFS 的方法要求边权非负。$n=2\times10^5$ 时递归 DFS 在 Python 中容易栈溢出，建议使用上面这种显式栈的写法。

---

## 10. 二分图匹配

### 10.1 建模：车的放置【W10 p1】

**题意。** $N\times M$ 的棋盘（$N,M\le100$），只有给定的 $K$ 个格子可以放棋子。最多能放几个车，使任意两个车不同行、不同列？另外，有多少个格子是「重要的」，即单独禁用这个格子会使最大值减小？

**建模（笔记）：**

- 构造二分图 $G$，顶点集 $V=(R,C)$，左侧是所有行，右侧是所有列，边集 $E\subseteq R\times C$。
- 格子 $c=(r_i,c_j)$ 对应边 $r_i c_j$。
- 不同行不同列 ⇔ 选出的边两两没有公共端点，也就是一个**匹配**。所以问题是求**最大匹配**（maximum matching）。
- 「重要格子」⇔ 这条边**属于每一个最大匹配**。

### 10.2 增广路（Augmenting Path）【W10 p1】

**定义。** 一条路径满足：(i) 两个端点都是未匹配点；(ii) 路径上的边在「非匹配边」和「匹配边」之间交替。

**性质：** 把增广路上每条边的匹配状态取反（toggle），匹配的大小就会增加 1。笔记用四组彩色图演示了「找到增广路 → 取反 → 匹配变大」的过程。

**定理（笔记）：** Matching is maximal ⇔ no augmenting paths exist.

> ⚠️ **术语勘误【W10 p1】**：这里应为**最大匹配（maximum matching）**，即 Berge 定理：一个匹配是最大匹配，当且仅当不存在增广路。**极大匹配（maximal matching）**是另一个概念，指不能再直接加入任何一条边的匹配，它不一定是最大匹配，也可能仍然存在增广路。英语的 maximal 和 maximum 只差一个词尾，含义却不同，需要注意。

### 10.3 Kuhn 算法（匈牙利算法）【W10 p2】

**流程（笔记流程图）：**

```mermaid
flowchart TD
    A["初始化：匹配为空"] --> B{"左侧还有没检查过的<br/>未匹配顶点吗？"}
    B -- "没有" --> E["结束"]
    B -- "有" --> C["从它出发 DFS 找增广路"]
    C -- "没找到" --> B
    C -- "找到" --> D["沿增广路取反"]
    D --> B
```

**复杂度：** $O(VE)$。每个左侧顶点做一次 DFS，每次 $O(E)$。车的放置题中 $V\le200$、$E=K\le10^4$，笔记记作 $O(N^3)$。

**补充实现：**

```python
def kuhn(n_left, adj, n_right):            # adj[u]：左侧 u 能连到的右侧顶点
    match_r = [-1] * n_right               # 右侧顶点当前匹配的左侧顶点
    def try_kuhn(u, seen):
        for v in adj[u]:
            if seen[v]: continue
            seen[v] = True
            # v 还没匹配，或者 v 的原配能改去匹配别的点 -> 找到增广路
            if match_r[v] == -1 or try_kuhn(match_r[v], seen):
                match_r[v] = u             # 沿路径取反
                return True
        return False
    return sum(try_kuhn(u, [False] * n_right) for u in range(n_left))
```

### 10.4 「重要格子」：必须边判定【W10 p1】

**课堂做法：**

1. 先跑一次 Kuhn，$O(VE)=O(N^3)$，得到一个最大匹配，大小为 $k$。
2. 只有**这个匹配中的边**才可能是重要的：如果某条边不在这个最大匹配中，删掉它最大匹配仍然是 $k$。所以依次删除匹配中的每一条边，**重跑 Kuhn**，看最大值是否下降。
3. 匹配中最多 $\min(N,M)$ 条边，总复杂度 $O(N^4)$。

### 10.5 例题 27：带墙的车放置【W10 p2】

**题意。** $n\times n$ 的网格（$n\le100$）上有一些墙，墙会阻挡车的攻击。在空格上放尽量多的车，使它们互不攻击。

**建模（笔记图示）：**

- 把每一行被墙隔开的每一段连续空格看作一个**行段**（蓝色），作为左侧顶点；把每一列中被墙隔开的每一段看作一个**列段**（绿色），作为右侧顶点。
- 每个空格恰好属于一个行段和一个列段，对应一条边。
- 同一行段（或列段）中最多放一个车，所以答案就是这个二分图的**最大匹配**。

**复杂度（笔记）：** $O(VE)=O\big((n^2+n^2)\cdot n^2\big)=O(n^4)$。

---

## 11. 知识点之间的联系

### 11.1 依赖关系图

```mermaid
flowchart TD
    DFS["DFS"] --> BT["回溯<br/>(W1 棋盘, W2 哈密顿回路)"]
    BT --> DLX["Dancing Links = 回溯 + 十字链表<br/>(W3-W4)"]
    DFS --> ORD["DFS 序：子树变区间<br/>(W7)"]
    DFS --> TJ["Tarjan ord/low 求桥<br/>(W9)"]
    DFS --> KU["Kuhn：DFS 找增广路<br/>(W10)"]
    DFS --> DIA["两次 DFS 求直径<br/>(W9)"]
    BFS["BFS"] --> SS["状态空间最短步数<br/>(W2 8 数码)"]
    BFS --> PRE["树上路径最大边 O(V²) 预处理<br/>(W8)"]
    SS -.-|"BFS 求距离 + DFS 选字典序"| BT
    DSU["并查集<br/>(W5)"] --> KR["Kruskal<br/>(W6)"]
    DSU --> WD["带权 / 关系 DSU<br/>(W5)"]
    WD --> KP["背包计数<br/>(W5)"]
    RELAX["松弛操作"] --> DJ["Dijkstra / Bellman-Ford / Floyd<br/>(W4)"]
    DJ -.-|"结构几乎相同"| PR["Prim<br/>(W6)"]
    KR --> MST["MST"]
    PR --> MST
    MST --> SMST["次小 MST / 唯一性<br/>+ 倍增 LCA (W6)"]
    MST --> FREE["MST + 路径最大边<br/>(W8)"]
    MST --> CNT["MST 计数 (W8)"]
    MST -.->|"推广到有向图"| MSA["最小树形图 朱刘算法<br/>(W8)"]
    SEG["线段树<br/>(W7)"] --> ORD
    TJ --> BTREE["缩点成桥树"] --> DIA
```

### 11.2 课程中反复出现的思想

| 思想 | 出现位置 |
|---|---|
| **建模转化：把原问题变成标准问题** | 数独 / 拼板 → 精确覆盖；打井 → 最小树形图（虚拟源点）；车的放置 → 二分图匹配；子树 → 区间（DFS 序）；加边消桥 → 树的直径；真话者 → DSU + 背包 |
| **逆向思维** | 8 数码反向 BFS；邀请卡用反图；离线删边改为倒序加边 |
| **预处理 + 快速查询** | 8 数码全状态表；路径最大边 $O(V^2)$ 预处理；倍增 LCA |
| **虚拟点** | 虚拟水源（W8）；虚拟根配合大权值 $S$ 判无解（W8） |
| **回溯的「恢复现场」** | 普通 DFS 中撤销标记；DLX 中 RECOVER 与 REMOVE 互逆 |
| **只换一条边** | 次小 MST（W6）；免费边（W8）；必须边判定（W10，每次删一条边） |
| **代数性质决定能否用懒标记** | 线段树要求结合律、封闭性（W7），懒标记还要求分配律和可复合 |

### 11.3 易混概念对比

| 概念 A | 概念 B | 区别 |
|---|---|---|
| DFS | BFS | 见 2.3 节：前者适合枚举全部方案和字典序，后者适合无权图最短路 |
| 回溯 | 舞蹈链 | 舞蹈链**就是**回溯，只是用十字链表做到 $O(1)$ 删除和恢复，并用最少列优先来剪枝 |
| Dijkstra | Prim | 结构相同；Dijkstra 的 key 是「到源点的距离」，Prim 的 key 是「到当前树的最短边」 |
| Kruskal | Prim | 前者按边贪心并用 DSU 判环，适合稀疏图；后者按点扩展，朴素 $O(V^2)$ 版本适合完全图（卡车历史、空间站） |
| MST | 最小树形图 | 无向 vs 有向；有向时「每点选最小入边」可能成环，需要缩点（朱刘算法） |
| 最大匹配（maximum） | 极大匹配（maximal） | 见 10.2 节勘误 |
| 回边 | 横叉边 | 无向图的 DFS 中只有树边和回边，不存在横叉边 |
| 普通 DSU | 带权 DSU | 后者额外维护结点到根的「差值」或「关系」，路径压缩时要同步累加 |
| 贪心找零 | DP 找零 | 只有面额满足特定条件时贪心才最优（W1 Q2 的前提）；面额任意时必须用 DP（W1 Q1） |

---

## 12. 笔记勘误与存疑汇总

| # | 位置 | 原内容 | 问题 / 建议 | 类型 |
|---|---|---|---|---|
| 1 | W1 p2 棋盘 DFS | `col_used[i] = True/False` | 变量名应为 `cols_used`，下标应为 `col` | 代码错误 |
| 2 | W2 p1 8 数码 | `curr_state` / `current_state` 混用 | 统一变量名 | 代码错误 |
| 3 | W2 p1 8 数码 | `if new_state is not in bfs_tree` 等 | 应为 `not in` | 语法错误 |
| 4 | W2 p1 8 数码 | `while (s := input())` | 读到文件末尾会抛出 EOFError，建议改用 `sys.stdin` | 健壮性 |
| 5 | W2 p1 8 数码 | 样例输出 `ullddrurdllurdruldr` | BFS 得到的是另一条同样长 19 的最短解，需要特判接受 | 说明 |
| 6 | W3 p4 DLX | 复杂度 $O(c^n)$，$c\approx1$ | 直观说法；最坏情况仍为指数级（NP 完全） | 存疑 |
| 7 | W4 p4 Dijkstra | `while q non-empty` | 应为 `pq` | 笔误 |
| 8 | W4 p4 Floyd | 未写复杂度 | 补充：$O(V^3)$ | 缺失 |
| 9 | W5 p1 带权 DSU | `W[i] = W[j] − W[i] − v` | 应为 `W[r_i] = v − W[i] + W[j]`（已推导并验证） | 公式笔误 |
| 10 | W5 p1 作业调度 | 只有题面和简图 | 解法为补充内容（排序 + DSU 找最晚空槽） | 缺失 |
| 11 | W5 p3 真话者 | `dp[p1][#components] = 1` | 下标顺序反了，应为 `dp[#components][p1]` | 笔误 |
| 12 | W1 p1 Q2 | 「It turns out Σ W\B is optimal」 | 只有结论没有证明，建议对拍验证 | 存疑 |
| 13 | W6 p2 卡车历史 | 「Answer: some star graph, $O(N^2)$」 | 有反例（MST 为 3，最优星形图为 4）；标准做法是 Prim $O(N^2)$。**需要人工确认原意** | 结论存疑 |
| 14 | W7 p1 线段树 | 建树 $O(n\log n)$ | 递归建树为 $O(n)$ | 补充说明 |
| 15 | W7 p2 区间开方 | 复杂度批注字迹不清 | 以「每个数最多开方约 6 次」的分析为准 | 存疑 |
| 16 | W7 p4 二项式展开 | 最后一项写作 $b^3x^3$ | 应为常数项 $b^3$ | 笔误 |
| 17 | W8 p4 MST 计数 | 只写了复杂度 | 解法（矩阵树定理 + 辗转相除消元）为补充内容 | 缺失 |
| 18 | W10 p1 | 「Matching is maximal ⇔ no augmenting paths」 | 应为 maximum（Berge 定理） | 术语 |

---

## 13. 学习总结与后续建议

### 13.1 课程要点回顾

1. **搜索**：DFS 回溯的「选择 → 递归 → 撤销」三步；BFS 求无权最短步数；反向 BFS 预处理整个状态空间；舞蹈链是用十字链表加速的回溯。
2. **建模**：精确覆盖的「决策是行，约束是列」；把各种问题转成最短路、MST、树形图、二分图匹配、区间问题。
3. **数据结构**：并查集（普通 / 带权 / 关系）、线段树（懒标记、线段树上二分、仿射标记）、倍增 LCA（作为工具出现）。
4. **图论**：三种最短路，MST 及其变形（次小、计数、免费边），最小树形图，Tarjan 求桥与边双连通，二分图最大匹配。

### 13.2 复杂度速查表

| 算法 / 数据结构 | 时间复杂度 | 出处 |
|---|---|---|
| 不规则棋盘回溯 | $O({}^nP_k)$ | W1 |
| 找零 DP（Q1） | $O(\sum W\cdot(\lvert D\rvert+\lvert W\rvert))$ | W1 |
| 找零贪心（Q2） | $O(\lvert D\rvert+\lvert W\rvert)$ | W1 |
| 精确覆盖暴力 | $O(2^N\cdot MN)$ | W3 |
| Dijkstra（堆） | $O((V+E)\log V)$ | W4 |
| Bellman-Ford | $O(VE)$ | W4 |
| Floyd-Warshall | $O(V^3)$（补充） | W4 |
| 离线删边（倒序 DSU） | $O(V+E+Q)$（再乘 $\alpha$ 因子） | W5 |
| 次小 MST（倍增 LCA） | $O(E\log V)$ | W6 |
| 卡车历史（完全图 Prim） | $O(N^2)$ | W6（补充修正） |
| 线段树单次操作 | $O(\log n)$ | W7 |
| 路径最大边预处理 | $O(V^2)$ | W8 |
| 朱刘算法 | $O(mn)$ | W8 |
| MST 计数 | $O(M\log M+N^3\log P)$ | W8 |
| Tarjan 求桥 | $O(V+E)$ | W9 |
| Kuhn 算法 | $O(VE)$ | W10 |
| 重要格子（逐边删除重跑） | $O(N^4)$ | W10 |
| 带墙的车放置 | $O(n^4)$ | W10 |

### 13.3 后续学习建议

> 📌 **以下均为补充建议，不是课堂内容。**

1. **自己动手实现一遍**：DLX、朱刘算法、Tarjan、Kuhn、懒标记线段树是本课程中代码量最大、细节最多的部分。建议不看笔记独立写一遍，再用本文给出的样例检验。
2. **把勘误表里的点逐条推导一遍**，特别是带权 DSU 的合并公式和卡车历史的「星形图」结论，可以加深对定义的理解。
3. **课程自然的下一步**：
   - 连通性：点双连通分量和割点、有向图强连通分量（Tarjan SCC），与 W9 的 ord/low 框架一致。
   - 匹配：Hopcroft–Karp（$O(E\sqrt V)$）、König 定理（最小点覆盖 = 最大匹配）、网络流（最大流 / 最小割）。
   - 树：倍增 LCA 的完整实现、树链剖分（把 W7 的 DFS 序思想推广到路径）。
   - DP：本课程 DP 内容较少，可以系统学习背包、区间 DP、状压 DP。
4. **Python 竞赛注意事项**：递归深度（`sys.setrecursionlimit`，或改写为显式栈）、用 `sys.stdin` 快速读入、海象运算符 `:=`、`nonlocal`。这些在课堂代码中都出现过。
