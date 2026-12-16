# Informatics Olympiad Class Notes Summary (Infor Class Week 1–10)

> **About this document**
> - Source material: `Infor Class Week 1 Notes.pdf` through `Infor Class Week 10 Notes.pdf` in this directory, 10 files and 41 pages in total. All are class notes exported from Xournal++, containing printed problem statements and code together with handwritten annotations and board work.
> - Sources are cited as **[W<week> p<page>]**, e.g. [W4 p4] means page 4 of the Week 4 notes.
> - Content in `> 📌 Supplementary note` blocks is **not from the class**. It was added to aid understanding and should be kept separate from the course material.
> - `> ⚠️ Erratum / Questionable` blocks mark typos, code errors, or debatable conclusions in the notes. Chapter 12 has the complete list.
> - All code in the notes is **Python**, and this document uses Python throughout. Every piece of code labelled "supplementary implementation" has been run locally against small test cases.

---

## Table of Contents

1. [Course Overview](#1-course-overview)
2. [Search and Backtracking: DFS / BFS / State Space](#2-search-and-backtracking-dfs--bfs--state-space)
3. [Exact Cover and Dancing Links](#3-exact-cover-and-dancing-links)
4. [Dynamic Programming and Greedy](#4-dynamic-programming-and-greedy)
5. [Disjoint Set Union](#5-disjoint-set-union)
6. [Shortest Paths](#6-shortest-paths)
7. [Spanning Trees: MST and Minimum Arborescence](#7-spanning-trees-mst-and-minimum-arborescence)
8. [Segment Tree](#8-segment-tree)
9. [Graph Connectivity: Tarjan's Bridges and 2-Edge-Connected Components](#9-graph-connectivity-tarjans-bridges-and-2-edge-connected-components)
10. [Bipartite Matching](#10-bipartite-matching)
11. [Connections Between Topics](#11-connections-between-topics)
12. [Errata and Open Questions](#12-errata-and-open-questions)
13. [Summary and Further Study](#13-summary-and-further-study)

---

## 1. Course Overview

### 1.1 Weekly Contents

| Week | Main topics | Representative problems / key points |
|---|---|---|
| W1 | Intro to DP, greedy, DFS backtracking | Paying with change; placing pieces on an irregular board; 8-puzzle statement |
| W2 | BFS, state-space search, backtracking | 8-puzzle (precomputation by reverse BFS); shortest and lexicographically smallest 8-puzzle; Hamiltonian cycles on a regular dodecahedron; exact cover statement |
| W3 | Exact cover, Dancing Links (DLX) | Brute force $O(2^N\cdot MN)$; cross-linked lists; REMOVE/RECOVER/DANCE; Sudoku modelling |
| W4 | DLX modelling, shortest paths | Scored Sudoku; triangular piece puzzle; Dijkstra / Bellman-Ford / Floyd-Warshall; back to the barn; invitation cards (forward and reverse graph) |
| W5 | Disjoint set union | Planar point connectivity; weighted DSU (prefix-sum relations); unit job scheduling with deadlines; offline edge deletion; truth-tellers and liars (DSU + knapsack counting) |
| W6 | Minimum spanning tree | Kruskal / Prim; Agri-Net; Truck History; Space Station; MST uniqueness and second-best MST |
| W7 | Segment tree | Range sum / max; lazy propagation; range square root; destroyed villages; vases (binary search on a segment tree); DFS order; posters (coordinate compression); affine-transform lazy tags |
| W8 | Advanced MST, minimum arborescence | Maximising a ratio with one free edge (MST + path maximum edge); Chu–Liu/Edmonds; wells and water channels; arborescence with any root; counting MSTs |
| W9 | Tarjan, bridges, 2-edge connectivity | Bridge template; cheapest bridge to destroy; adding edges to make a graph 2-edge-connected; adding one edge to minimise bridges (tree diameter) |
| W10 | Maximum bipartite matching | Rook placement; augmenting paths; Kuhn's algorithm; "important" cells; rook placement with walls |

**File reading status:** all 10 PDFs were read successfully. Printed text was extracted with `pdftotext`, and handwritten annotations were read visually page by page. The following 6 pages are blank: W2 p5, W6 p4, W7 p5, W8 p5, W9 p3, W10 p3. The following content appears in two consecutive weeks and is merged into one place here: the 8-puzzle statement (W1 p2 and W2 p1), the exact cover statement (W2 p4 and W3 p1), and the scored Sudoku figure (W3 p5 and W4 p1).

### 1.2 Topic Map

```mermaid
flowchart LR
    A["Search basics<br/>DFS / BFS / backtracking<br/>(W1-W2)"] --> B["Exact cover + Dancing Links<br/>(W3-W4)"]
    A --> T["Tarjan's bridges<br/>(W9)"]
    A --> K["Kuhn bipartite matching<br/>(W10)"]
    A --> ST["Segment tree + DFS order<br/>(W7)"]
    D["DP and greedy<br/>(W1, W5)"] --> U["Disjoint set union<br/>(W5)"]
    U --> M["Minimum spanning tree<br/>(W6)"]
    SP["Shortest paths<br/>(W4)"] --> M
    M --> MA["Minimum arborescence / advanced MST<br/>(W8)"]
    T --> TD["Bridge tree + tree diameter<br/>(W9)"]
```

### 1.3 Course Storyline

The course falls roughly into two parts:

1. **First half (W1–W4): search.** It starts from plain DFS backtracking and BFS state-space search, then moves on to Knuth's Dancing Links, which is essentially backtracking on an efficient data structure.
2. **Second half (W4–W10): graph theory and data structures.** In order: shortest paths, disjoint set union, minimum spanning trees, segment trees, minimum arborescences, Tarjan's bridge algorithm, and bipartite matching.

The method running through the whole course is **reduction by modelling**: rewrite the original problem as a known standard problem. For example, Sudoku becomes exact cover, the wells problem becomes a minimum arborescence, rook placement becomes bipartite matching, subtree operations become range operations, and adding an edge to remove bridges becomes finding a tree diameter.

---

## 2. Search and Backtracking: DFS / BFS / State Space

### 2.1 Depth-First Search and Backtracking (DFS / Backtracking)

**1. Concept.** Backtracking uses DFS to enumerate all possible decision sequences systematically: make a choice, recurse, undo the choice on return (restore the state), then try the next choice.

**2. Core template (the common structure of the W1 and W2 code)**

```text
dfs(state):
    if termination condition reached: record answer; return
    for each feasible choice:
        if invalid: continue
        mark choice          # visited[v] = True / cols_used[c] = True / path.append(v)
        dfs(next state)
        undo choice          # restore state
```

#### Problem 1: Pieces on an Irregular Board [W1 p2]

**Statement.** The board has an irregular shape; `#` marks cells where a piece may be placed. The board fits in an $n\times n$ bounding box ($n\le 8$). Place $k$ identical pieces so that no two share a row or column, and count the arrangements. Input ends with `-1 -1`.

**Idea.** Decide row by row: the current row either gets no piece (`dfs(row+1, placed)`) or gets one on an available `#` cell whose column is not yet used. The notes give the complexity as $O({}^{n}P_{k})$, the number of permutations.

**Class code (corrected; see the erratum below):**

```python
while True:
    n, k = map(int, input().split())
    if (n, k) == (-1, -1): break
    board = [input() for _ in range(n)]

    ans = 0
    cols_used = [False] * n
    def dfs(row, placed):
        nonlocal ans            # note in class: look up nonlocal, useful for recursion
        if placed == k:
            ans += 1
            return
        if row == n: return
        dfs(row + 1, placed)                    # no piece in this row
        for col in range(n):
            if board[row][col] == '.' or cols_used[col]:
                continue
            cols_used[col] = True               # the notes write col_used[i]
            dfs(row + 1, placed + 1)
            cols_used[col] = False              # backtrack: restore state

    dfs(0, 0)
    print(ans)
```

> ⚠️ **Erratum [W1 p2]**: the original code defines `cols_used` but then writes `col_used[i] = True / False` inside the loop. The variable name does not match and the index `i` is undefined, so it raises `NameError` at runtime. The correct form is `cols_used[col]`. Also, checking `placed == k` before `row == n` is correct: an arrangement is counted as soon as $k$ pieces are placed, without needing to reach the last row.

#### Problem 2: Hamiltonian Cycles on a Regular Dodecahedron [W2 p3–p4]

**Statement.** A regular dodecahedron has 12 faces and 20 vertices, with 3 edges meeting at each vertex. Twenty cities sit on these vertices, and the input gives the 3 neighbours of each city. Each query gives a start $m$; output, in lexicographic order, every cycle that starts at $m$, visits every other city exactly once, and returns to $m$. Annotation in the notes: each query outputs **exactly 60 lines**.

**Key points:**

- **Sort** each adjacency list. If DFS expands neighbours in increasing order, the output is automatically in lexicographic order.
- Use `path` to record the route and `visited` to avoid repeats, undoing both when backtracking.
- The notes specifically introduce Python's **walrus operator** `:=`, which assigns and tests in one while condition.

```python
adj = {}
for i in range(1, 21):
    adj[i] = list(sorted(map(int, input().split())))

while (m := int(input())) != 0:
    path = [m]
    visited = [False] * 21      # 1-based index
    visited[m] = True
    count = [0]                 # wrapped in a list so the nested function can modify it

    def dfs(u):
        if len(path) == 20:
            if m in adj[u]:                     # the last vertex must lead back to the start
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

> 📌 **Supplementary note**: in the notes, the `len(path) == 20` branch only `return`s when `m in adj[u]` holds. Otherwise execution continues into the for loop, but every vertex is already visited, so the loop does nothing and the result is still correct. The version above moves `return` outside the if, which is clearer. Here `count = [0]` serves the same purpose as `nonlocal` in Problem 1: both let a nested function modify an outer variable.

### 2.2 Breadth-First Search and State Space (BFS / State Space Search)

**1. Concept.** BFS expands states layer by layer, from near to far. In an **unweighted graph** (every step costs the same), the number of steps at which BFS first reaches a state is the shortest number of steps.

**2. State-space graph.** In the 8-puzzle, each board layout is a vertex and each legal move is an edge. The notes [W2 p1] draw a "queue A→B→C→D→E" diagram with each state ticked off in turn, plus a state F that is disconnected from the others, meaning it cannot reach the goal, i.e. `unsolvable`.

#### Problem 3: The 8-Puzzle (single solve, possibly unsolvable) [W1 p2, W2 p1]

**Statement.** Input a 3×3 layout with `x` as the blank. Output a sequence of `u/d/l/r` moves (the direction the blank moves) that turns the layout into `12345678x`, or output `unsolvable` if that is impossible. The notes give TL 5000 ms and ML 32768 kB.

**Idea from class (red annotations):**

1. Solve **every** 8-puzzle state in one go.
2. Answer each query by table lookup.

The method is a **reverse BFS** from the goal state `12345678x`, recording for each reachable state a path that leads to the goal.

```python
from collections import deque

target = "12345678x"
bfs_tree = {target: ""}                 # state -> move sequence from that state to target
q = deque([(target, target.index("x"))])
# BFS runs backwards from target: moving the blank by +3 is a down move in the reverse graph,
# which corresponds to "u" (blank moves up) in the original problem; likewise for the others
moves = [(-3, "d"), (3, "u"), (-1, "r"), (1, "l")]

while q:
    curr_state, pos = q.popleft()
    current_path = bfs_tree[curr_state]
    for offset, solution_char in moves:
        npos = pos + offset
        if npos < 0 or npos >= 9: continue
        if offset == -1 and pos % 3 == 0: continue     # in the leftmost column, cannot go left
        if offset == 1 and pos % 3 == 2: continue      # in the rightmost column, cannot go right
        state_list = list(curr_state)                  # the notes write current_state
        state_list[pos], state_list[npos] = state_list[npos], state_list[pos]
        new_state = "".join(state_list)
        if new_state not in bfs_tree:                  # the notes write is not in
            bfs_tree[new_state] = solution_char + current_path   # new move goes at the front
            q.append((new_state, npos))

import sys
for s in sys.stdin:                                    # the notes write while (s := input())
    s = "".join(s.split())
    if not s: continue
    print(bfs_tree.get(s, "unsolvable"))
```

**Why is the new character prepended?** In the reverse BFS, a new state $B$ is reached from state $A$. In the original problem, $B$ first takes one step to $A$, then follows $A$'s path to the goal. So $B$'s solution is "the step $B\to A$" followed by "$A$'s solution", which means the new character must go at the front.

> ⚠️ **Erratum [W2 p1]**: ① `curr_state` and `current_state` are mixed, which raises `NameError`. ② `is not in` is not valid Python syntax; it should be `not in`. ③ `while (s := input())` raises `EOFError` at end of file; `for s in sys.stdin` is more robust.
>
> **Verification**: the corrected code reaches **181440** states in total. For the sample `2 3 4 1 5 x 7 6 8` it outputs `ullddrurdllurrdlurd`, of length 19, and simulating it does reach the goal. The sample output in the notes is `ullddrurdllurdruldr`, also of length 19, so both are shortest solutions. The original problem should accept any valid solution (special judge).

> 📌 **Supplementary note**: 181440 = 9!/2. The 8-puzzle states split into two classes by the parity of their inversion count, and the classes cannot reach each other, so exactly half of all states are reachable from any given state. This is where `unsolvable` comes from.

#### Problem 4: Shortest and Lexicographically Smallest 8-Puzzle [W2 p2]

**Statement.** Given a start state and a goal state, with a solution guaranteed and $T\le 200$ test cases. Output the minimum number of moves; among equally short solutions, output the lexicographically smallest move sequence.

**Idea from class (blue annotation):**

> **Backwards BFS precomp + Forward DFS with depth capped**, with the DFS greedily preferring lexicographically smaller moves.

Concretely, in two steps:

1. **Reverse BFS precomputation**: BFS from the goal to get the exact distance $dist$ from every state to the goal.
2. **Forward depth-capped DFS**: from the start, try moves at each step in lexicographic order `d < l < r < u`, and only take directions satisfying $dist(\text{next state}) = dist(\text{current state}) - 1$. Any such direction lies on some shortest path, so greedily taking the first one in lexicographic order works with no backtracking.

> 📌 **Supplementary note**: because the goal differs between test cases, you can relabel the tiles by "number → its position in the goal" so that all queries share a single goal layout. One BFS table then serves every query. The class notes do not cover this.

### 2.3 DFS vs BFS

| Aspect | DFS / backtracking | BFS |
|---|---|---|
| Data structure | Recursion stack | Queue (`collections.deque`) |
| Good for | Enumerating **all** solutions (W1 board, W2 Hamiltonian cycles), feasibility checks | **Shortest number of steps** in an unweighted graph (W2 8-puzzle) |
| Lexicographic order | Comes for free by expanding in order | Needs extra work, e.g. W2 p2's "BFS for distances + DFS greedy by lexicographic order" |
| Memory | Proportional to depth | Proportional to the width of a layer or the whole state count |
| Later in the course | Dancing Links (W3), Tarjan (W9), Kuhn (W10), DFS order (W7), tree diameter (W9) | Path-maximum precomputation can also use BFS (W8 p1 annotation "DFS/BFS precomp") |

---

## 3. Exact Cover and Dancing Links

### 3.1 The Exact Cover Problem [W2 p4, W3 p1, W4 p1]

**Definition.** Given an $N\times M$ 0/1 matrix ($1\le N,M\le 1000$), select some rows so that **every column has a 1 in exactly one selected row**.

**Input format.** The first line gives the number of rows and columns. Each subsequent line first gives the number of 1s in that row, then the column indices of those 1s. Output the number of selected rows and their indices, or `NO` if there is no solution.

**Sample:**

```text
6 7
3 1 4 7
2 1 4
3 4 5 7
3 3 5 6
4 2 3 6 7
2 2 7
```

The answer is `3 2 4 6`: row 2 {1,4}, row 4 {3,5,6} and row 6 {2,7} cover each of columns 1–7 exactly once.

**Brute-force complexity.** Enumerating all row subsets and checking each costs $O(2^N\cdot MN)$ [W3 p1].

**Manual backtracking [W3 p1, lower half].** Choose a row r, delete all rows conflicting with r and all columns r covers. The matrix shrinks step by step until it becomes the empty matrix `( )`, meaning a solution has been found. Dancing Links exists to perform exactly this "delete → recurse → restore" efficiently.

### 3.2 Dancing Links (DLX) [W3 p2–p4]

**1. Background.** Proposed by Donald E. Knuth. The notes mention his other contributions in passing: he designed TeX and popularised big-O notation.

**2. Data structure: cross-linked circular doubly linked lists.** Every 1 in the matrix is a node $i$ with four pointers:

```mermaid
flowchart TB
    U["U(i) up"] <--> I(("i"))
    I <--> D["D(i) down"]
    L["L(i) left"] <--> I
    I <--> R["R(i) right"]
```

- The L/R pointers link the nodes of the same **row** into a ring, and the U/D pointers link the nodes of the same **column** into a ring.
- Each column has a header $C_k$. All column headers and the root header 0 are linked into one row via L/R (see the diagram of 0, C1…C4 and R0…R4 in [W3 p3]).
- Deleting a node only changes the pointers of its left/right (or up/down) neighbours and **leaves the node's own pointers untouched**. So undoing the changes in reverse order restores it in $O(1)$. Annotation in the notes: RECOVER is reversing remove.

**3. Basic operations [W3 p3]**

| Operation | Effect |
|---|---|
| `REMOVE(col)` | ① Unlink the column header from the header list; ② for every row with a 1 in that column, unlink that row's other nodes from their respective columns |
| `RECOVER(col)` | Inverse of REMOVE, restoring in reverse order |
| `BUILD(sizeR, sizeC)` | Create the column headers (annotated as trivial) |
| `INSERT(row, col)` | Insert a node at (row, col) |
| `DANCE()` | Recursive search |

**4. The DANCE procedure [W3 p4]**

```mermaid
flowchart TD
    S["DANCE()"] --> A{"Any column left<br/>to the right of header 0?"}
    A -- "No" --> OK["Solution found, return"]
    A -- "Yes" --> B["Pick column c with fewest 1s, REMOVE(c)"]
    B --> C["For each row r with a 1 in column c:<br/>add r to the answer,<br/>REMOVE the columns of r's other nodes"]
    C --> D["Recursive DANCE()"]
    D -- "Success" --> OK
    D -- "Failure" --> E["Restore the columns touched by r,<br/>try the next row"]
    E --> C
    C -- "All rows fail" --> F["RECOVER(c), return failure"]
```

The notes' own wording: Dancing is iteratively deleting + recovering rows/columns. ① If header 0 has no column to its right, we have a solution; ② select the minimal column and delete it; ③ iterate over every row with a 1 in this column, enumerating it as the chosen row; ④ call DANCE() again, and if there is no solution, recover the row and continue; ⑤ if no solution at all, return.

**5. Essence [W4 p1]:** Dancing Links = **backtracking (DFS)** on a highly efficient data structure.

**6. Complexity.** The notes write "Theoretical Complexity: $O(c^n)$, where $c\sim 1$".

> ⚠️ **Questionable [W3 p4]**: "$O(c^n)$, $c\approx1$" is an intuitive statement meaning that the fewest-column heuristic keeps the branching of the actual search tree very small. It is not a rigorous complexity bound: exact cover is NP-complete, and DLX is still exponential in the worst case.

**7. Supplementary implementation (Python, verified on the sample above; it outputs rows 2, 4 and 6)**

```python
class DLX:
    def __init__(self, ncols):                    # node 0 is the root header, 1..ncols are column headers
        n = ncols + 1
        self.L = [(i - 1) % n for i in range(n)]; self.R = [(i + 1) % n for i in range(n)]
        self.U = list(range(n)); self.D = list(range(n))
        self.C = list(range(n)); self.row = [0] * n; self.S = [0] * n   # S[c]: number of 1s in column c

    def add_row(self, r, cols):                   # i.e. INSERT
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

    def recover(self, c):                         # exactly the reverse order of remove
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
        while k != 0:                             # pick the column with the fewest 1s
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

### 3.3 DLX Modelling: "Decisions Are Rows, Constraints Are Columns"

The recipe: **each possible decision becomes a row, and each constraint that must be satisfied exactly once becomes a column.**

#### Problem 5: Sudoku [W3 p5, W4 p1]

| Item | 9×9 Sudoku | 4×4 Sudoku (the W4 p1 example) |
|---|---|---|
| Decisions (rows) | Put w in (r, c): $9\times9\times9=729$ rows | ≤ 64 placement rows |
| Constraints (columns) | ① row r has w; ② column c has w; ③ box b has w (computed from (r,c)); ④ cell (r,c) is filled. $81\times4=324$ columns in total | 16 columns of each of the 4 kinds, 64 in total |
| Number of 1s | 4 per row, $729\times4=2916$ in total | 4 per row |

For example, the row "put 3 at (1,1)" has a 1 only in the 4 columns [column 1 has 3], [row 1 has 3], [box 1 has 3], [(1,1) is filled], and 0 everywhere else. For digits already given in the puzzle, build only the corresponding row, or select that row in advance.

#### Problem 6: Scored Sudoku [W3 p5, W4 p1]

The board is divided into concentric rings, with cell values ×6, ×7, ×8, ×9, ×10 from the outside in. Find the valid filling with the highest total score.

**Conclusion from class:** reuse the Sudoku model (≤729 rows, 324 columns) **and maintain the current score during backtracking** (score maintenance during backtracking). Here finding one solution is not enough to return: the whole tree must be searched while keeping the maximum.

#### Problem 7: Triangular Piece Puzzle [W4 p2]

A triangular board of 55 balls comes with 12 differently shaped pieces (the annotations classify shapes as "8 pentominoes", "3 types", "1 type", etc.), and rotations and reflections are allowed. Given a partially completed configuration, find how to complete it.

| Item | Count |
|---|---|
| Constraint: cell (i,j) is covered | 55 columns |
| Constraint: piece p is used | 12 columns |
| Total | **67 columns** |
| Decision: piece P placed at (i,j) after r rotations and s reflections | Upper bound $12\times55\times4\times2=5280$ rows |
| Actual legal placements (empty board) | **2730** rows |

---

## 4. Dynamic Programming and Greedy

> The course does not teach DP theory systematically. DP appears mainly in the W1 change problem and the W5 knapsack counting, and greedy appears in W1 Q2 and the W5 job scheduling. Only what actually appears in the notes is covered below.

### 4.1 Problem 8: Paying with Change [W1 p1]

**Statement.** Coin denominations $D$ (sorted and distinct); the wallet holds a multiset of coins $W$ summing to $S$. You want to buy an item costing $P\le S$. The cashier always gives change with the **fewest coins**. How much should you hand over so that, after receiving change, your wallet holds as few coins as possible? If several amounts work, give the smallest.

**Class idea for Q1 (no other constraints):**

- Annotation: use **max dp** on the wallet side and **min dp** on the change side.
- Change side: let $dp[i]$ be the fewest coins needed to make amount $i$,

$$
dp[i]=\begin{cases}1, & i\in D\\ \min\limits_{j\in D,\ j\le i} dp[i-j]+1, & i\notin D\end{cases}
$$

  The notes warn to **watch out for underflow**: $i-j$ must not go negative.
- To output the actual coins used, keep a **back pointer** recording that $i$ came from $i-j$.
- Complexity given in the notes: $O\big(\sum W\cdot(|D|+|W|)\big)$.

> 📌 **Supplementary note (expanding the class idea)**: let the amount paid be $X$. On the paying side compute $g[X]$, the **maximum** number of coins that can be spent while making **exactly** $X$ from the wallet (a bounded-coin max-dp, $O(S\cdot|W|)$). On the change side compute $dp[X-P]$ (min-dp, $O(S\cdot|D|)$). The final number of coins in the wallet is $|W|-g[X]+dp[X-P]$. Minimising over $X\in[P,S]$ gives exactly the $O(S(|D|+|W|))$ stated in the notes.

**Class idea for Q2 (the greedy change is guaranteed optimal) (pink annotations):**

1. Suppose you hand over **everything** in the wallet; the cashier greedily gives change for $S-P$, and call the returned multiset of coins $B$.
2. Clearly the coins in $W\cap B$ never needed to be handed over: they would just come straight back.
3. The notes' conclusion: It turns out $\sum (W\setminus B)$ is optimal, i.e. hand over the coins of $W\setminus B$.
4. Complexity $O(|D|+|W|)$.

> ⚠️ **Questionable**: for Q2 the notes only write "It turns out … is optimal" and **give no proof**. It relies on the premise that greedy change is optimal. When reviewing, work through the argument yourself or cross-check it against the Q1 DP.

### 4.2 0/1 Knapsack Counting [W5 p3]

See Section 5.6, "Truth-tellers and liars": treat each connected component as an item that picks one side or the other, and use $dp$ to count the ways to get exactly $p_1$ divine people.

### 4.3 Greedy: Unit Job Scheduling with Deadlines [W5 p1]

**Statement.** $n$ jobs, each taking unit time, with profit $p[i]\ge0$ and deadline $d[i]\ge1$. Choose a subset $S$ maximising total profit such that for every $t\ge1$

$$
\big|S\cap\{i: d[i]\le t\}\big|\le t .
$$

The notes only circle $d[i]$ and draw a timeline at the bottom of the page with a small chain of boxes "pointing to root", hinting at **maintaining time slots with a DSU**.

> 📌 **Supplementary note (standard solution, not written in the notes)**: sort by profit in decreasing order, and for each job find "the latest free time slot $\le d[i]$". If found, occupy that slot and point its parent to the previous slot; if the slot found is slot 0, there is no room and the job is skipped. The DSU makes each lookup nearly $O(1)$, for a total of $O(n\log n)$, dominated by sorting. Correctness of this greedy follows from matroid theory.

### 4.4 Greedy vs DP

| | Greedy | Dynamic programming |
|---|---|---|
| How decisions are made | Make the locally optimal choice at each step, never look back | Enumerate all transitions of each subproblem and take the best |
| Correctness requirement | Needs proof, e.g. an exchange argument or matroid | Optimal substructure + no aftereffects |
| Examples in class | W1 Q2 (greedy change known to be optimal), W5 job scheduling, Kruskal/Prim (W6) | W1 Q1 (change with arbitrary denominations), W5 knapsack counting |
| Typical pitfall | With arbitrary denominations, greedy change is **not necessarily** optimal, which is why Q1 needs DP | Getting state or index order reversed (see the erratum in 5.6) |

---

## 5. Disjoint Set Union

### 5.1 Basic DSU

**1. Concept.** Maintain a collection of disjoint sets, supporting two operations: `find(x)` returns the representative (root) of x's set, and `union(x, y)` merges two sets.

**2. Supplementary implementation (path compression + union by size)**

```python
par = list(range(n)); size = [1] * n
def find(x):
    while par[x] != x:
        par[x] = par[par[x]]       # path halving
        x = par[x]
    return x
def union(a, b):
    a, b = find(a), find(b)
    if a == b: return False
    if size[a] < size[b]: a, b = b, a
    par[b] = a; size[a] += size[b]
    return True
```

> 📌 **Supplementary note**: with both path compression and union by rank (size), the amortised cost per operation is $O(\alpha(n))$, where $\alpha$ is the inverse Ackermann function and can be treated as a constant in practice.

#### Problem 9: Online Connectivity of Planar Points [W5 p1]

Given $N$ points in the plane and a constant $d$. Support two online operations: (i) add a point $v$ and connect it to every already-added point within distance $\le d$; (ii) ask whether $u$ and $v$ are connected.

**Method:** each time a point is added, compare its distance to every already-added point and merge when the distance is $\le d$. The notes give two complexities: $O(N^2+Q)$ and $O(QN)$.

### 5.2 Weighted DSU: Maintaining Prefix-Sum Relations [W5 p1]

**Statement.** There is an unknown prefix-sum sequence $S[0..N]$ with $S[0]=0$. Read $M$ relations $S[B]-S[A-1]=V$ online. If the difference can be derived from previously accepted relations, accept it if consistent and reject it otherwise; if it cannot be derived, accept it. Output the number of rejected relations.

**Core definition:** each node additionally stores its difference from its parent:

$$
W[i]=S[i]-S[\mathrm{par}(i)] .
$$

**find (updating weights during path compression):**

```text
r = find(par(i))
W[i] += W[par(i)]        # by now W[par(i)] is already relative to the root
par(i) = r               # result: W[i] = S[i] - S[r]
```

**query + merge(i, j, v)**, meaning the relation $S[i]-S[j]=v$ with $i=B$, $j=A-1$:

- **Case ① $r_i=r_j$**: the difference within the same set is already determined. If $W[i]-W[j]\ne v$, reject the relation.
- **Case ② $r_i\ne r_j$**: set $\mathrm{par}(r_i)=r_j$ and assign $W[r_i]$.

> ⚠️ **Erratum [W5 p1]**: the notes write the merge assignment as `W[i] = W[j] − W[i] − v`. Deriving from the definition:
> $$W[r_i]=S[r_i]-S[r_j]=\big(S[i]-W[i]\big)-\big(S[j]-W[j]\big)=v-W[i]+W[j].$$
> So it should be **`W[r_i] = v − W[i] + W[j]`**: the left side is $r_i$, not $i$, and $v$ has a plus sign. This agrees with the test $W[i]-W[j]=v$ in case ①. The correction was verified on random data (zero rejections when all relations are consistent).

**Supplementary implementation:**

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

### 5.3 Relation DSU

A special case of the weighted DSU: the weight only records whether a node is the **same** as or **different** from its root, which can be stored as a weight modulo 2. See Section 5.6.

### 5.4 Offline Edge Deletion: Reversing Time [W5 p2]

**Statement.** In an undirected graph, each vertex has a weight $(p[i],-i)$. Support offline: (i) delete edge $uv$; (ii) for vertex $u$, find in its connected component the vertex $v$ with $p[v]>p[u]$ that maximises $(p[v],-v)$, or return -1.

**Idea from class:** a DSU cannot delete, but it can merge. So read all operations first, start from the final state, and **process them in reverse**: each deletion becomes adding the edge back, queries are answered as usual, and finally the answers are output in reverse order. Each DSU root maintains the maximum $(p,-v)$ in its set. Complexity $O(V+E+Q)$, times an $\alpha$ factor.

### 5.5 DSU for Time Slots

See the unit job scheduling with deadlines in Section 4.3.

### 5.6 Problem 10: Truth-Tellers and Liars [W5 p2–p3]

**Statement.** An island has $p_1$ divine people (who always tell the truth) and $p_2$ devilish people (who always lie). Given statements "$x_i$ says $y_i$ is divine (yes) or not (no)". The original problem asks whether all divine people can be identified uniquely; the notes change it to "**in how many ways can people be assigned**".

**Key reduction (red annotations):**

- yes ⇔ $x_i$ and $y_i$ are **the same kind**. If a truth-teller says the other is a truth-teller, the other really is; if a liar says the other is a truth-teller, the other is actually a liar. Either way the two are the same kind.
- no ⇔ $x_i$ and $y_i$ are **different kinds**.

**Steps:**

1. Use a relation DSU to track whether each person is the same kind as or a different kind from the root of their component.
2. Each component splits into two groups of sizes $(c_0, c_1)$. The component has only two choices: the $c_0$ group is divine, or the $c_1$ group is divine. In the notes' example, components {2,3} and {1,4} each contain one D and one L.
3. **0/1 knapsack counting**: let $dp[i][j]$ be the number of ways to pick exactly $j$ divine people from the first $i$ components,

$$
dp[i][j]=\big[c_0\le j\big]\,dp[i-1][j-c_0]+\big[c_1\le j\big]\,dp[i-1][j-c_1].
$$

4. If $dp[\#\text{components}][p_1]=1$, the assignment is unique, and the divine people can be recovered by backtracking through the DP table.

> ⚠️ **Erratum [W5 p3]**: the notes write the answer as `dp[p1][#components] = 1`, which reverses the index order of the state $dp[i][j]$ ($i$ is the component index, $j$ the number of people). It should be $dp[\#\text{components}][p_1]=1$.

---

## 6. Shortest Paths

### 6.1 Relaxation [W4 p4]

All three shortest-path algorithms are built on **relaxation**. For an edge $u\to v$:

$$
d[v]\leftarrow\min\big(d[v],\ d[u]+w(u,v)\big).
$$

In Dijkstra, relaxation is followed by `pq.decrease_key(v, d[v])`.

### 6.2 The Three Algorithms (original pseudocode from the notes) [W4 p4]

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
  for w:            -- the intermediate vertex must be the outermost loop
    for u:
      for v:
        d[u][v] = min(d[u][v], d[u][w] + d[w][v])
```

> ⚠️ **Small typo**: `while q non-empty` in the Dijkstra pseudocode should be `while pq non-empty`.

**Supplementary implementation (Python has no decrease_key; "lazy deletion" is the usual substitute):**

```python
import heapq
def dijkstra(n, adj, s):
    dist = [float('inf')] * (n + 1); dist[s] = 0
    h = [(0, s)]
    while h:
        du, u = heapq.heappop(h)
        if du > dist[u]: continue          # stale heap entry, discard
        for v, w in adj[u]:
            if du + w < dist[v]:
                dist[v] = du + w
                heapq.heappush(h, (dist[v], v))
    return dist
```

### 6.3 Comparison

| Algorithm | Problem type | Complexity | Negative edges | Notes |
|---|---|---|---|---|
| Dijkstra | Single source | $O((V+E)\log V)$ (notes) | ❌ Not supported | Each time, the vertex with the smallest $d$ is popped and its distance is final |
| Bellman-Ford | Single source | $O(VE)$ (notes) | ✅ Supported | A shortest path has at most $V-1$ edges, so $V-1$ rounds of relaxation suffice |
| Floyd-Warshall | All pairs | Not given in the notes; **supplement: $O(V^3)$** | ✅ Supported (no negative cycles) | Essentially DP: only the first $w$ vertices may be used as intermediates |

> 📌 **Supplementary note**: if Bellman-Ford can still relax an edge after $V-1$ rounds, the graph contains a negative cycle. Floyd's intermediate vertex $w$ must be the outermost loop because it is the DP stage.

### 6.4 Problem 11: Back to the Barn [W4 p3]

$N\le1000$ landmarks, $T\le2000$ **undirected** edges with weights 1–100; find the shortest distance from landmark $N$ to landmark 1. A direct application of Dijkstra. The notes list the three algorithm names on this page and give their pseudocode on the next.

### 6.5 Problem 12: Invitation Cards (forward + reverse graph) [W4 p5–p6]

**Statement.** A directed graph with $P,Q\le10^6$. Each volunteer leaves stop 1 (CCS) in the morning for their assigned stop and returns to CCS in the evening. Find the minimum total cost of all round trips.

**Key technique:**

- Outbound: single-source shortest paths from 1, $\sum_v d_{\to}(1,v)$.
- Return: shortest paths from every vertex to 1. **Reverse every edge** and run single-source shortest paths from 1 again.
- Answer $=\sum_v d(1,v)+\sum_v d_{\text{rev}}(1,v)$.

**Sample check (second case).** The notes mark each vertex's round-trip distance in pink: 0, 65, 80, 65, which sum to **210**, matching the sample output (verified by running). With data up to $10^6$, heap-optimised Dijkstra is required.

---

## 7. Spanning Trees: MST and Minimum Arborescence

### 7.1 Definition of a Minimum Spanning Tree [W6 p3]

- **Spanning tree**: a subgraph $T=(V',E')$ of a connected undirected graph $G=(V,E)$ such that $V'=V$ and $T$ is connected and acyclic.
- **Minimum spanning tree (MST)**: the spanning tree with the smallest total edge weight.

### 7.2 Kruskal and Prim [W6 p1]

| | Kruskal | Prim |
|---|---|---|
| Description in class | **Sort** edges by weight ascending; for each edge $uv$, skip it if $u$ and $v$ are already in the same component, otherwise join them and update the DSU | Initialise $T$ with 1 vertex and repeatedly add the minimum edge connecting $u\in T$ to $v\notin T$ |
| Depends on | Sorting + **DSU** (Chapter 5) | Almost the same structure as Dijkstra, with the key replaced by "shortest edge to the tree" |
| Complexity (supplement) | $O(E\log E)$ | Naive $O(V^2)$, suited to dense / complete graphs; heap-optimised $O(E\log V)$ |

**Problem 13: Agri-Net [W6 p1].** Given a distance matrix between $N\le100$ farms, find the MST. The answer for the sample 4×4 matrix is **28**, i.e. 4+8+16 (verified by running).

### 7.3 Graph Construction: Implicit Complete Graphs

#### Problem 14: Truck History [W6 p1–p2]

Each truck type is encoded as a 7-character string, and the distance between two types is the number of differing positions (Hamming distance), with $N\le2000$. Find a "derivation tree" minimising $\sum d$ and output $1/\sum d$. This is an MST on a complete graph; the sample answer is 1/3.

Annotations in the notes:

- **Fact**: $d(u,v)\le d(u,w)+d(w,v)$, the triangle inequality.
- A hand-drawn comparison of two spanning trees: "$8+1+1+2$ → $7+O(N^2)$" vs "$7+2+1+1$ → $7+O(N)$".
- Conclusion: **Answer: some star graph. $O(N^2)$ to test all.**

> ⚠️ **Questionable [W6 p2]**: the conclusion "the optimum is always some star graph" **does not hold**. Counterexample: `aaaaaaa, baaaaaa, bbaaaaa, bbbaaaa`. The MST is a path with total weight **3**, while the best star centred at any vertex has total weight at least **4** (verified by running). The notes' third sample (the first string is at distance 7 from all others, and the others are pairwise at distance 2) happens to have a star as its optimum, which may be where the conclusion came from. **Please check what this annotation originally meant.** The standard approach is **naive Prim in $O(N^2)$** on the $N\le2000$ complete graph, without explicitly building the roughly $2\times10^6$ edges.

#### Problem 15: Space Station [W6 p2–p3]

Each cell is a sphere $(x,y,z,r)$ in 3D space. Intersecting or touching spheres are directly connected; otherwise a corridor is needed, costing the shortest distance between the two surfaces. The notes give the edge weight:

$$
d\big((x_1,y_1,z_1,r_1),(x_2,y_2,z_2,r_2)\big)=\max\Big(0,\ \sqrt{(x_1-x_2)^2+(y_1-y_2)^2+(z_1-z_2)^2}-r_1-r_2\Big).
$$

Build the complete graph with this formula and find the MST. Intersecting spheres get weight 0, so they are connected automatically.

### 7.4 Second-Best MST and MST Uniqueness [W6 p3]

**Statement.** Decide whether the MST of a connected undirected graph is unique.

**Key fact.** Starting from an MST, **swapping a single edge** is enough to obtain a (non-strict) second-best spanning tree.

**Proof sketch (notes).** If two swaps were needed to obtain the second-best MST, the tree after just the first swap would be better, contradicting "second-best".

**Algorithm:**

1. Find the MST, $O(E\log V)$.
2. For each edge $uv$ not in the MST:
   1. Adding $uv$ to the MST creates a cycle;
   2. Delete the edge $e$ on that cycle (in the MST) with the largest weight **that differs from the weight of $uv$** ($w(e)\ne w(uv)$);
   3. This yields another spanning tree.
3. The second-best MST is the best of the trees obtained in step 2. The MST is unique if and only if no non-tree edge $uv$ has a weight equal to the maximum edge weight on the tree path from $u$ to $v$.

**How to find "the maximum edge on the tree path from $u$ to $v$" quickly:** the notes say to use **binary lifting LCA**. Precomputation $O(V\log V)$, each query $O(\log V)$, total $O(E\log V)$.

> 📌 **Supplementary note**: in binary lifting, $up[k][v]$ stores the $2^k$-th ancestor of $v$ and $mx[k][v]$ the maximum edge weight on that stretch, with $mx[k][v]=\max(mx[k-1][v],\ mx[k-1][up[k-1][v]])$. To query, first lift $u$ and $v$ to the same depth, then lift both together, taking the maximum along the way.

### 7.5 MST + Path Maximum Edge: The Free-Edge Ratio [W8 p1]

**Statement.** $n<1000$ points in the plane, point $i$ having value $p_i$. Build a spanning tree with Euclidean edge lengths and make one tree edge $(u,v)$ free. Let $A=p_u+p_v$ and $B$ be the total length of the other $n-2$ edges; maximise $A/B$.

**Idea from class:**

- Key question: how fast can we find **the minimum spanning tree that must contain a given edge $(u,v)$** (excluding that edge's own weight)? Can it be $O(1)$ per edge?
  - If $uv\in$ MST: $B=\text{MST}-w(uv)$.
  - Otherwise: adding $uv$ to the MST forms a cycle; remove the **maximum edge** on the $u$-$v$ path, giving $B=\text{MST}-\text{maxedge}(u,v)$.
- "maxedge" for all pairs is precomputed by DFS/BFS in $O(V^2)$, after which each query is $O(1)$. Annotation: "√ DFS/BFS precomp".
- Enumerate all $O(n^2)$ edges, compute $A/B$, and take the maximum.

### 7.6 Minimum Arborescence [W8 p1–p4]

**1. Definition.** The "spanning tree" of a directed graph is a **spanning arborescence**: a directed rooted tree with all edges pointing away from the root. The minimum arborescence (MSA) is the one with the smallest total edge weight.

**2. Chu–Liu/Edmonds algorithm**, with complexity $O(mn)$ per the notes, for $n\le100$, $m\le10^4$, root 1:

```mermaid
flowchart TD
    A["① Each v ≠ root picks its cheapest in-edge x_v → v"] --> N{"Some vertex has no in-edge?"}
    N -- "Yes" --> X["No solution"]
    N -- "No" --> B{"② Do these edges form a cycle?"}
    B -- "No cycle" --> OK["These edges are the minimum arborescence"]
    B -- "Cycle C" --> C["③ Contract cycle C into a supernode c;<br/>for each edge a→b entering the cycle:<br/>w(a→c) = w(a→b) − w(x_b→b)"]
    C --> D["④ Recurse on the contracted graph"]
    D --> A
```

**Why are we done when step ② finds no cycle?** The notes list three points:

- (a) $|V|-1$ edges are chosen with no cycle, so the graph has a single (weakly) connected component that looks like a tree;
- (b) every $v\ne r$ has exactly one in-edge, so it is an arborescence;
- (c) every vertex picked its cheapest in-edge, so it is minimal.

The notes first wrote "#E = #V−1 ⇒ 1 tree component + several components with a cycle", then crossed it out and replaced it with (a)(b)(c) above.

**Intuition for the weight change:** choosing $a\to b$ to enter the cycle means giving up the cycle's original in-edge $x_b\to b$. So the real added cost is the difference $w(a\to b)-w(x_b\to b)$.

**Example from the notes [W8 p2].** Root $r$, edges $r\to a=5$, $r\to b=6$, $a\to b=1$, $b\to a=2$.

1. Cheapest in-edges: $a$ picks $b\to a$ (2), $b$ picks $a\to b$ (1), forming a cycle.
2. Contract into $c$: $w(r\to c)$ via $a$ is $5-2=3$, via $b$ is $6-1=5$; take 3.
3. Result: add $r\to a$, drop $x_a\to a$ (i.e. $b\to a$); the final choice is $r\to a$ (5) and $a\to b$ (1), total **6** (matches the supplementary implementation's output).

**Supplementary implementation ($O(nm)$):**

```python
INF = float('inf')
def zhuliu(n, root, edges):            # edges: [(u, v, w)], vertices numbered 0..n-1
    res = 0
    while True:
        inw = [INF] * n; pre = [-1] * n
        for u, v, w in edges:                         # ① cheapest in-edge of each vertex
            if u != v and w < inw[v]: inw[v] = w; pre[v] = u
        if any(v != root and inw[v] == INF for v in range(n)):
            return None                               # some vertex unreachable: no solution
        inw[root] = 0; cnt = 0
        idx = [-1] * n; vis = [-1] * n
        for v in range(n):                            # ② find cycles
            res += inw[v]; x = v
            while vis[x] != v and idx[x] == -1 and x != root:
                vis[x] = v; x = pre[x]
            if x != root and idx[x] == -1:            # found a new cycle, number its vertices
                y = pre[x]
                while y != x: idx[y] = cnt; y = pre[y]
                idx[x] = cnt; cnt += 1
        if cnt == 0: return res                       # no cycle, done
        for v in range(n):
            if idx[v] == -1: idx[v] = cnt; cnt += 1
        edges = [(idx[u], idx[v], w - inw[v])         # ③ contract and reweight
                 for u, v, w in edges if idx[u] != idx[v]]
        n, root = cnt, idx[root]                      # ④ recurse (written as a loop here)
```

### 7.7 The Virtual Source / Virtual Root Technique [W8 p3–p4]

#### Problem 16: Wells and Water Channels [W8 p3]

$n\le1000$ houses at $(x,y,z)$. House $i$ can dig its own well at cost $X\cdot z_i$, or get water from house $j$ through an allowed directed channel $j\to i$ at cost $Y\cdot\text{taxicab}(i,j)$, plus an extra $Z$ for a pump if $z_i>z_j$. Find the minimum total cost so that every house has water.

**Idea from class:** the first idea was two steps: ① choose which houses are water sources; ② choose edges so that the sources reach every house. This was crossed out and replaced by "**step ② alone is enough**":

- Add a virtual **true water source** (TRUE WATER SOURCE) with an edge of weight $X\cdot z_i$ to each house $i$, representing digging a well.
- Find the **minimum arborescence** rooted at this virtual vertex.

#### Problem 17: Minimum Arborescence with Any Root [W8 p3–p4]

A directed graph with $n\le1000$, $m\le10^4$, where the root may be chosen freely. Find the cost of the minimum arborescence and the chosen root, or output "impossible". The notes cross out "smallest index on ties" in the statement and change it to "output any valid answer on ties".

**Technique:**

1. Add a virtual root with an edge of weight $S$ to every vertex, where $S$ is "large enough".
2. Find the minimum arborescence from the virtual root. If $S$ is large enough, any valid solution uses **only one** virtual edge (annotation: We cannot use two red edges!). The vertex that edge points to is the real root.
3. What counts as "large enough":

$$
S=\Big(\sum_v \text{largest in-edge}(v)\Big)+1 ,
$$

   which is an upper bound on the weight of any MSA. Another common choice is $S=\sum w+1$.

4. If the original graph has an MSA, the result is $S+w(\text{MSA})<2S$. **If the result is $\ge 2S$, at least two virtual edges were used, so output "impossible".**

### 7.8 Counting MSTs [W8 p4]

**Statement.** An undirected weighted graph with $n\le100$, $m\le1000$; count its minimum spanning trees modulo $p$, where $p\le10^9$ is **not necessarily prime**.

The notes **only give the complexity** $O(M\log M+N^3\log P)$.

> 📌 **Supplementary note (not expanded in the notes)**: the standard method groups edges by weight. Every MST uses the same number of edges of each weight, and after processing all edges below a given weight, the connectivity is the same. For each group, contract the components already connected into single vertices, count that group's ways with the **matrix-tree theorem** (Kirchhoff: the number of spanning trees equals the determinant of any cofactor of the Laplacian matrix), and multiply the counts of all groups. Since the modulus may not be prime, modular inverses are unavailable, so the determinant is computed by **Gaussian elimination with Euclid-style row reduction**, which is where $N^3\log P$ comes from.

---

## 8. Segment Tree

### 8.1 Structure and Requirements [W7 p1]

**1. Structure.** A binary tree in which each node manages an interval $[L..R]$, with the left and right children managing $[L..mid]$ and $[mid+1..R]$; the depth is $O(\log n)$. The notes use the array `[1,1,3,5,6,8,1,5]` as an example, draw each node's range sum, and show how the query $[3..7]$ splits into $[3..4]$, $[5..6]$, $[7..7]$.

**2. The information stored at each node must satisfy (notes):**

1. **Closure**: merging the information of two subintervals gives information of the same kind.
2. **Associativity**: $(a\cdot b)\cdot c=a\cdot(b\cdot c)$.
3. **Identity**: optional, used to represent an empty interval.

Examples that satisfy these include sum, maximum, minimum, and the longest-prefix / longest-suffix combination of Section 8.4.

**3. Complexity (notes).** Point update $O(\log n)$, range query $O(\log n)$; the notes write construction as $O(n\log n)$.

> 📌 **Supplementary note**: building the tree recursively bottom-up takes only $O(n)$, since there are only about $2n$ nodes. It is $O(n\log n)$ only if the tree is built by inserting elements one at a time with point updates.

**4. Basic problems [W7 p1]**

- $n\le5\times10^4$: point add, range sum.
- $n\le2\times10^5$: point assignment, range maximum.

### 8.2 Range Updates and Lazy Propagation [W7 p1]

**Statement.** $n\le10^5$; add $c$ to every element of $[l,r]$ and query range sums, using 64-bit integers.

**Idea (illustrated in the notes).** When adding 2 to $[3..7]$, the update is **not pushed down to the leaves**. Instead, the fully covered nodes ($[3..4]$, $[5..6]$, $[7..7]$) get **a +2 tag**, and their range sums are updated immediately; e.g. the sum of $[3..4]$ goes from 8 to 12. Later, when a child of such a node is accessed, the tag is pushed down (propagation), costing $O(1)$ each time. So a range update also costs only $O(\log n)$.

**Supplementary implementation (range add, range sum):**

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
    def _apply(self, o, l, r, c):          # put a +c tag on node o
        self.s[o] += c * (r - l + 1); self.z[o] += c
    def _push(self, o, l, r):              # push the tag down to both children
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

Checked against the array in the notes: in `[1,1,3,5,6,8,1,5]`, elements 3–7 (indices 2–6) sum to 23; after adding 2 to them the sum is 33.

### 8.3 Problem 18: Range Square Root [W7 p2]

**Statement.** $n\le10^5$ positive integers with total $<2^{63}$. Operations: replace each element of $a[l..r]$ with $\lfloor\sqrt{a_i}\rfloor$, and query range sums. Note that the input may give $l>r$, which must be swapped first.

**Key pruning:** if a node's **interval length equals its interval sum**, every element in it is 1 and taking square roots changes nothing, so **skip it**. Otherwise recurse down to the leaves by brute force.

> 📌 **Supplementary note**: any number below $2^{63}$ becomes 1 after at most about 6 square roots. So each element is brute-force updated only a constant number of times, and the total complexity is about $O(6\,n\log n+q\log n)$.
>
> ⚠️ **Questionable**: the complexity annotation for this problem in the notes is hard to read, roughly "$\alpha(O(\frac{n}{q}\log n))$", and its meaning is unclear. Rely on the supplementary analysis above.

### 8.4 Problem 19: Destroying and Restoring Villages [W7 p2–p3]

**Statement.** $n$ villages in a row. Three operations: destroy village $x$; restore the most recently destroyed village (track destruction order with a **stack**); query the length of the longest intact run containing $x$, or 0 if $x$ is destroyed.

**Method 1 (notes):** each node $[L..R]$ maintains its **longest intact prefix** and **longest intact suffix**.

- Merge: $\text{prefix}=L.\text{prefix}+\begin{cases}R.\text{prefix}, & L\text{ fully intact}\\0, & \text{otherwise}\end{cases}$, with the suffix handled symmetrically.
- Operation 1 is almost trivial: update the leaf and propagate upward (toggle, then propagate up). Operation 2 is the inverse of operation 1.
- Operation 3: $\text{prefix of }[x..]+\text{suffix of }[..x]-1$, because $x$ itself is counted once in the prefix and once in the suffix.

**Method 2 (notes p3):** answer $=$ (position of the first destroyed village $\ge x$) $-$ (position of the last destroyed village $\le x$) $-1$. This turns into min/max queries: maintain the minimum and maximum of destroyed positions.

### 8.5 Problem 20: Vases (Binary Search on a Segment Tree) [W7 p3]

**Statement.** $n$ vases ($0..n-1$), all initially empty. Operation 1: given $A$ and $F$, starting at position $A$ and moving right, put flowers one at a time into empty vases until the $F$ flowers are used up or there are no vases left, and output the positions of the first and last vases filled; output failure if none can be filled. Operation 2: empty $[A..B]$ and output how many flowers were removed.

**Idea:**

- The segment tree maintains range sums of a 0/1 array, i.e. the number of empty vases in a range.
- Operation 2: flowers removed $=(B-A+1)-\text{empty}(A..B)$, then assign the range $[A..B]$ to empty (range assignment needs a lazy tag).
- Operation 1: let $E$ be the number of empty vases in $[A..]$. If $E=0$, fail; otherwise fill the 1st through $\min(F,E)$-th empty vases from $A$ onward.
- **Turn "the $k$-th empty vase at or after $A$" into "the $k'$-th empty vase globally"**: $k'=k+(\text{number of empty vases before }A)$.
- **Walking down a segment tree**: start at the root; if the left child has $\ge k$ empty vases, go left; otherwise subtract the left child's count from $k$ and go right. Complexity $O(\log n)$.

### 8.6 Problem 21: DFS Order Turns Subtrees into Intervals [W7 p4]

**Statement.** A rooted tree with $n\le5\times10^4$ nodes (annotation: need not be binary). Operation 1: assign task $y$ to $x$, so $x$'s whole subtree now does $y$, overwriting earlier assignments. Operation 2: query $x$'s current task, or -1 if it has none.

**Key: DFS order turns subtrees into intervals.** Number nodes in DFS visit order, recording entry time $in[x]$ and exit time $out[x]$. The subtree of $x$ is exactly the contiguous interval $[in[x],out[x]]$, so the problem becomes "range assignment + point query" on a segment tree.

### 8.7 Problem 22: Posters (a Coordinate Compression Pitfall) [W7 p4]

**Statement.** A wall of length $10^7$; $n\le10^4$ posters are put up in order, poster $i$ covering $[l_i,r_i]$. How many posters are at least partly visible at the end?

The coordinate range is too large, so it must first be **compressed**. The notes point out a classic pitfall:

- Example $[1,10]$, $[1,4]$, $[6,10]$: compressing directly turns 1, 4, 6, 10 into the adjacent 1, 2, 3, 4, so the original position 5 disappears and the first poster is wrongly judged fully covered.
- **Fix**: if two adjacent coordinates differ by $\ge2$, **insert a dummy point** between them to preserve the gap.

After compression, perform range assignments in order and finally count how many distinct colours remain visible.

### 8.8 Problem 23: Add / Multiply / Assign with Power Sums (affine lazy tags) [W7 p4]

**Statement.** $n\le10^5$ values, initially 0. Range operations: ① add $c$; ② multiply by $c$; ③ assign $c$; ④ query $\sum a_i^p$ for $p\in\{1,2,3\}$, modulo 10007.

**Idea from class:**

1. **All three updates are affine transformations** $x\mapsto ax+b$:
   - Add $c$: $x\mapsto 1\cdot x+c$
   - Multiply by $c$: $x\mapsto c\cdot x+0$
   - Assign $c$: $x\mapsto 0\cdot x+c$
2. Two conditions for lazy tags to work (notes):
   - **Distributivity**: $(a+b)\cdot c=a\cdot c+b\cdot c$. Here "$+$" means merging the information of two subintervals, and "$\cdot c$" means applying update $c$ to an interval. In other words, the update can be applied to each subinterval separately and the results merged.
   - **Composability**: two updates $c_1$, $c_2$ can be combined in $O(1)$ into a single update $c_3$ with $(a\cdot c_1)\cdot c_2=a\cdot c_3$. Affine transformations clearly compose: $a_2(a_1x+b_1)+b_2=(a_2a_1)x+(a_2b_1+b_2)$.
3. **Maintaining power sums: the binomial theorem.** Each node stores $s_1=\sum x$, $s_2=\sum x^2$, $s_3=\sum x^3$. After applying $x\mapsto ax+b$, from

$$
(ax+b)^3=a^3x^3+3a^2b\,x^2+3ab^2\,x+b^3
$$

   they can be updated in $O(1)$ (mind the order: compute $s_3$, then $s_2$, then $s_1$, each using the old values):

$$
\begin{aligned}
s_3' &= a^3 s_3 + 3a^2b\, s_2 + 3ab^2\, s_1 + b^3\,len\\
s_2' &= a^2 s_2 + 2ab\, s_1 + b^2\,len\\
s_1' &= a\, s_1 + b\,len
\end{aligned}
$$

> 📌 **Supplementary note**: the handwritten expansion in the notes writes the last term as $b^3x^3$; it should be the constant term $b^3$. When summing over an interval, the constant term is multiplied by the interval length $len$.

### 8.9 Segment Tree Problems at a Glance

| Problem | Information stored per node | Update type | Key technique |
|---|---|---|---|
| Point add, range sum | sum | Point | Basic |
| Point assign, range max | max | Point | Basic |
| Range add, range sum | sum + add tag | Range | Lazy propagation |
| Range square root | sum | Brute force to leaves | Prune when length = sum |
| Destroyed villages | Longest prefix / suffix (or min/max) | Point | Prefix/suffix merging; stack |
| Vases | Empty count + assignment tag | Range assignment | Walking down the tree to the k-th |
| Tasks on a tree | Task id + assignment tag | Range assignment | DFS order |
| Posters | Colour + assignment tag | Range assignment | Dummy points in compression |
| Add / multiply / assign, power sums | $s_1,s_2,s_3$ + affine tag $(a,b)$ | Range | Affine composition; binomial theorem |

---

## 9. Graph Connectivity: Tarjan's Bridges and 2-Edge-Connected Components

### 9.1 DFS Timestamps and low Values [W9 p1]

**Definitions (notes, for undirected graphs):**

- $ord[u]$ (also written $tin$): the moment DFS first discovers $u$.
- $low[u]$: initially $ord[u]$, then updated as follows:
  - after DFS descends the tree edge $u\to v$: $low[u]\leftarrow\min(low[u],low[v])$;
  - on a non-parent back edge $u\to w$: $low[u]\leftarrow\min(low[u],ord[w])$.

  Equivalently,

$$
low[u]=\min\big(ord[u],\ \{ord[w]\ :\ x\to w\text{ is a back edge, }x\text{ in the subtree of }u\}\big),
$$

  i.e. **the earliest vertex reachable from $u$'s subtree via a single back edge**.

**Edge classification in the DFS tree (notes):**

| Edge type | Meaning |
|---|---|
| Back edge | $u\to w$ where $w$ is an ancestor of $u$, $t_u>t_w$ |
| Forward edge | Points to a descendant in the subtree that is not a child |
| Cross edge | Points to a vertex that is neither ancestor nor descendant. Notes: **cannot occur** in a standard (undirected) DFS |

> 📌 **Supplementary note**: in an undirected graph, a forward edge is just a back edge seen from the other end, so only back edges need to be handled.

### 9.2 The Bridge Criterion

$$
\boxed{\ u\to v\ \text{(tree edge) is a bridge}\iff low[v]>ord[u]\ }
$$

Intuition: without using the edge $u\to v$, the subtree of $v$ cannot get back to $u$ or any ancestor of $u$.

### 9.3 Class Template (pseudocode) [W9 p1]

```text
# Each edge i in the graph is split into two halves, arc 2i and arc 2i+1, stored separately
dfs(u, from_e):
    ord[u] = low[u] = ++timer
    for each arc e = u -> v:
        if e == (from_e ^ 1): continue             # skip only the arc we came in on (not the parent vertex)
        if not ord[v]:
            dfs(v, e); low[u] = min(low[u], low[v])
            if low[v] > ord[u]: mark edge e/2 as a bridge
        else:
            low[u] = min(low[u], ord[v])           # back edge
    if low[u] == ord[u]: pop stack down to u       # the popped vertices form one 2-edge-connected component (2-edge CC)
```

**Why skip the incoming arc with `e ^ 1` rather than the parent vertex?** The notes draw an example: arcs 66 and 67 are reverses of each other ($66\oplus1=67$, $67\oplus1=66$). If $u$ and $v$ are joined by **multiple edges**, skipping only the arc we came in on means the other parallel edge is still treated as a back edge, so a multi-edge is not mistaken for a bridge. Skipping the parent vertex would skip both parallel edges and give a wrong answer.

**Supplementary implementation (Python, verified: in a triangle with a tail edge only the tail edge is a bridge; a double edge between two vertices is not a bridge):**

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

Complexity $O(V+E)$ [W9 p1].

### 9.4 Problem 24: Cheapest Bridge to Destroy [W9 p1]

**Statement.** An undirected multigraph with edge weights $w\ge0$. Remove exactly one edge to disconnect the graph, where removing edge $e$ costs $\max(w[e],1)$. Find the minimum cost. Output 0 if the graph is already disconnected, and -1 if no edge works (there is no bridge).

**Method (notes: Run Tarjan, $O(V+E)$):** first check connectivity and output 0 if disconnected. Otherwise find all bridges with Tarjan; the answer is the minimum of $\max(w,1)$ over bridges, or -1 if there are none. The meaning of $\max(w,1)$ is that even a bridge of weight 0 needs at least one person sent to destroy it.

### 9.5 Problem 25: Fewest Edges to Make a Graph 2-Edge-Connected [W9 p2]

**Statement.** A connected undirected graph ($n\le5000$, $m\le10^4$, multi-edges possible). What is the fewest number of edges to add so that every pair of vertices has two edge-disjoint paths between them?

**Idea:**

1. Find all 2-edge-connected components and **contract** them. Since bridges lie on no cycle, the result is a tree (the bridge tree).
2. Let $L$ be the **number of leaves** of this tree. Each new edge removes at most two leaves, so the answer is

$$
\left\lceil \frac{L}{2}\right\rceil=\frac{L+1}{2}\quad\text{(integer division)}.
$$

**Intuition for the construction (notes):** arrange the leaves in a row by DFS order and pair them up so that **every proper contiguous subinterval $I$ contains at least one point paired with a point outside $I$**. Then every tree edge is spanned by at least one new edge and stops being a bridge.

### 9.6 Problem 26: Add One Edge to Minimise Bridges [W9 p2]

**Statement.** A connected undirected multigraph ($n\le2\times10^5$, $m\le10^6$). Add **one** edge so that as few bridges as possible remain, and output that minimum.

**Idea:** the new edge stops every bridge on the bridge-tree path between its endpoints from being a bridge. So choose the **longest path** in the bridge tree, i.e. its diameter:

$$
\text{answer}=|\text{edges of the bridge tree}|-|\text{edges of the diameter}|.
$$

### 9.7 Tree Diameter: DFS Twice [W9 p2]

The diameter is defined as $\max d(u,v)$.

1. DFS from any vertex and find the farthest vertex; it is one endpoint of the diameter;
2. DFS again from that endpoint; the farthest vertex found is the other endpoint, and the distance between them is the diameter.

```python
def farthest(adj, s):                 # supplementary implementation: iterative DFS for the farthest vertex and its distance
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

> 📌 **Supplementary note**: the two-DFS method requires non-negative edge weights. With $n=2\times10^5$, recursive DFS easily overflows the stack in Python, so the explicit-stack version above is recommended.

---

## 10. Bipartite Matching

### 10.1 Modelling: Rook Placement [W10 p1]

**Statement.** An $N\times M$ board ($N,M\le100$) on which only $K$ given cells may hold a piece. What is the maximum number of rooks that can be placed so that no two share a row or column? Also, how many cells are "important", meaning that banning that cell alone lowers the maximum?

**Modelling (notes):**

- Build a bipartite graph $G$ with vertex set $V=(R,C)$: rows on the left, columns on the right, and edge set $E\subseteq R\times C$.
- Cell $c=(r_i,c_j)$ corresponds to edge $r_i c_j$.
- No two in the same row or column ⇔ the chosen edges share no endpoints, i.e. a **matching**. So the problem asks for a **maximum matching**.
- "Important cell" ⇔ the edge **belongs to every maximum matching**.

### 10.2 Augmenting Paths [W10 p1]

**Definition.** A path such that: (i) both endpoints are unmatched; (ii) its edges alternate between unmatched and matched.

**Property:** toggling the matched status of every edge on an augmenting path increases the size of the matching by 1. The notes illustrate "find an augmenting path → toggle → bigger matching" with four sets of coloured diagrams.

**Theorem (notes):** Matching is maximal ⇔ no augmenting paths exist.

> ⚠️ **Terminology erratum [W10 p1]**: this should say **maximum matching**, i.e. Berge's theorem: a matching is maximum if and only if no augmenting path exists. A **maximal matching** is a different concept: a matching to which no edge can be added directly. It is not necessarily maximum and may still have augmenting paths. The words maximal and maximum differ only in their ending but mean different things, so take care.

### 10.3 Kuhn's Algorithm (the Hungarian Algorithm) [W10 p2]

**Flow (flowchart in the notes):**

```mermaid
flowchart TD
    A["Initialise: matching is empty"] --> B{"Any unmatched left vertex<br/>not yet checked?"}
    B -- "No" --> E["Done"]
    B -- "Yes" --> C["DFS from it for an augmenting path"]
    C -- "Not found" --> B
    C -- "Found" --> D["Toggle along the augmenting path"]
    D --> B
```

**Complexity:** $O(VE)$. One DFS per left vertex, each $O(E)$. In the rook problem $V\le200$ and $E=K\le10^4$; the notes write $O(N^3)$.

**Supplementary implementation:**

```python
def kuhn(n_left, adj, n_right):            # adj[u]: right vertices reachable from left vertex u
    match_r = [-1] * n_right               # the left vertex currently matched to each right vertex
    def try_kuhn(u, seen):
        for v in adj[u]:
            if seen[v]: continue
            seen[v] = True
            # v is unmatched, or v's current partner can be rematched elsewhere -> augmenting path found
            if match_r[v] == -1 or try_kuhn(match_r[v], seen):
                match_r[v] = u             # toggle along the path
                return True
        return False
    return sum(try_kuhn(u, [False] * n_right) for u in range(n_left))
```

### 10.4 "Important Cells": Deciding Mandatory Edges [W10 p1]

**Method from class:**

1. Run Kuhn once, $O(VE)=O(N^3)$, to get a maximum matching of size $k$.
2. Only **edges in this matching** can be important: if an edge is not in this maximum matching, deleting it leaves the maximum at $k$. So delete each edge of the matching in turn, **rerun Kuhn**, and check whether the maximum drops.
3. The matching has at most $\min(N,M)$ edges, so the total complexity is $O(N^4)$.

### 10.5 Problem 27: Rook Placement with Walls [W10 p2]

**Statement.** An $n\times n$ grid ($n\le100$) has some walls, which block rook attacks. Place as many mutually non-attacking rooks as possible on empty cells.

**Modelling (illustrated in the notes):**

- Treat each maximal run of empty cells in a row, separated by walls, as a **row segment** (blue), forming the left vertices; treat each such run in a column as a **column segment** (green), forming the right vertices.
- Each empty cell belongs to exactly one row segment and one column segment, giving one edge.
- At most one rook fits in each row segment (or column segment), so the answer is the **maximum matching** of this bipartite graph.

**Complexity (notes):** $O(VE)=O\big((n^2+n^2)\cdot n^2\big)=O(n^4)$.

---

## 11. Connections Between Topics

### 11.1 Dependency Graph

```mermaid
flowchart TD
    DFS["DFS"] --> BT["Backtracking<br/>(W1 board, W2 Hamiltonian cycles)"]
    BT --> DLX["Dancing Links = backtracking + cross-linked lists<br/>(W3-W4)"]
    DFS --> ORD["DFS order: subtrees as intervals<br/>(W7)"]
    DFS --> TJ["Tarjan ord/low for bridges<br/>(W9)"]
    DFS --> KU["Kuhn: DFS for augmenting paths<br/>(W10)"]
    DFS --> DIA["Tree diameter by two DFS<br/>(W9)"]
    BFS["BFS"] --> SS["Shortest steps in state space<br/>(W2 8-puzzle)"]
    BFS --> PRE["O(V²) tree path maximum precomputation<br/>(W8)"]
    SS -.-|"BFS for distance + DFS for lexicographic order"| BT
    DSU["Disjoint set union<br/>(W5)"] --> KR["Kruskal<br/>(W6)"]
    DSU --> WD["Weighted / relation DSU<br/>(W5)"]
    WD --> KP["Knapsack counting<br/>(W5)"]
    RELAX["Relaxation"] --> DJ["Dijkstra / Bellman-Ford / Floyd<br/>(W4)"]
    DJ -.-|"almost the same structure"| PR["Prim<br/>(W6)"]
    KR --> MST["MST"]
    PR --> MST
    MST --> SMST["Second-best MST / uniqueness<br/>+ binary lifting LCA (W6)"]
    MST --> FREE["MST + path maximum edge<br/>(W8)"]
    MST --> CNT["Counting MSTs (W8)"]
    MST -.->|"generalised to directed graphs"| MSA["Minimum arborescence, Chu-Liu/Edmonds<br/>(W8)"]
    SEG["Segment tree<br/>(W7)"] --> ORD
    TJ --> BTREE["Contract into a bridge tree"] --> DIA
```

### 11.2 Recurring Ideas in the Course

| Idea | Where it appears |
|---|---|
| **Reduction by modelling: turn the problem into a standard one** | Sudoku / pieces → exact cover; wells → minimum arborescence (virtual source); rook placement → bipartite matching; subtrees → intervals (DFS order); adding an edge to remove bridges → tree diameter; truth-tellers → DSU + knapsack |
| **Working backwards** | Reverse BFS for the 8-puzzle; reverse graph for invitation cards; offline edge deletion becomes adding edges in reverse |
| **Precompute, then answer fast** | Full 8-puzzle state table; $O(V^2)$ path-maximum precomputation; binary lifting LCA |
| **Virtual vertices** | Virtual water source (W8); virtual root with large weight $S$ to detect impossibility (W8) |
| **Restoring state in backtracking** | Undoing marks in plain DFS; RECOVER as the inverse of REMOVE in DLX |
| **Change just one edge** | Second-best MST (W6); free edge (W8); mandatory edge check (W10, deleting one edge at a time) |
| **Algebraic properties decide whether lazy tags work** | Segment trees need associativity and closure (W7); lazy tags also need distributivity and composability |

### 11.3 Easily Confused Concepts

| Concept A | Concept B | Difference |
|---|---|---|
| DFS | BFS | See Section 2.3: the former suits enumerating all solutions and lexicographic order, the latter shortest paths in unweighted graphs |
| Backtracking | Dancing Links | Dancing Links **is** backtracking, just with cross-linked lists giving $O(1)$ delete/restore and the fewest-column-first heuristic for pruning |
| Dijkstra | Prim | Same structure; Dijkstra's key is "distance to the source", Prim's is "shortest edge to the current tree" |
| Kruskal | Prim | The former is greedy over edges with DSU cycle detection, suited to sparse graphs; the latter grows by vertices, and its naive $O(V^2)$ version suits complete graphs (Truck History, Space Station) |
| MST | Minimum arborescence | Undirected vs directed; in the directed case "each vertex picks its cheapest in-edge" may form cycles, which must be contracted (Chu–Liu/Edmonds) |
| Maximum matching | Maximal matching | See the erratum in Section 10.2 |
| Back edge | Cross edge | DFS on an undirected graph has only tree edges and back edges, never cross edges |
| Plain DSU | Weighted DSU | The latter also stores each node's "difference" or "relation" to its root, which must be accumulated during path compression |
| Greedy change | DP change | Greedy is optimal only when the denominations satisfy certain conditions (the premise of W1 Q2); with arbitrary denominations, DP is required (W1 Q1) |

---

## 12. Errata and Open Questions

| # | Location | Original | Problem / suggestion | Type |
|---|---|---|---|---|
| 1 | W1 p2 board DFS | `col_used[i] = True/False` | Variable should be `cols_used` and the index `col` | Code error |
| 2 | W2 p1 8-puzzle | `curr_state` / `current_state` mixed | Use one variable name | Code error |
| 3 | W2 p1 8-puzzle | `if new_state is not in bfs_tree` etc. | Should be `not in` | Syntax error |
| 4 | W2 p1 8-puzzle | `while (s := input())` | Raises EOFError at end of file; use `sys.stdin` instead | Robustness |
| 5 | W2 p1 8-puzzle | Sample output `ullddrurdllurdruldr` | BFS finds a different shortest solution of the same length 19; a special judge must accept it | Note |
| 6 | W3 p4 DLX | Complexity $O(c^n)$, $c\approx1$ | An intuitive statement; still exponential in the worst case (NP-complete) | Questionable |
| 7 | W4 p4 Dijkstra | `while q non-empty` | Should be `pq` | Typo |
| 8 | W4 p4 Floyd | No complexity given | Supplement: $O(V^3)$ | Missing |
| 9 | W5 p1 weighted DSU | `W[i] = W[j] − W[i] − v` | Should be `W[r_i] = v − W[i] + W[j]` (derived and verified) | Formula typo |
| 10 | W5 p1 job scheduling | Only the statement and a sketch | The solution is supplementary (sort + DSU for the latest free slot) | Missing |
| 11 | W5 p3 truth-tellers | `dp[p1][#components] = 1` | Indices reversed; should be `dp[#components][p1]` | Typo |
| 12 | W1 p1 Q2 | "It turns out Σ W\B is optimal" | Conclusion only, no proof; cross-check against DP | Questionable |
| 13 | W6 p2 Truck History | "Answer: some star graph, $O(N^2)$" | Counterexample exists (MST 3, best star 4); standard approach is Prim $O(N^2)$. **Original meaning needs checking** | Questionable conclusion |
| 14 | W7 p1 segment tree | Construction $O(n\log n)$ | Recursive construction is $O(n)$ | Supplementary note |
| 15 | W7 p2 range square root | Complexity annotation illegible | Rely on the "each number is rooted at most about 6 times" analysis | Questionable |
| 16 | W7 p4 binomial expansion | Last term written as $b^3x^3$ | Should be the constant term $b^3$ | Typo |
| 17 | W8 p4 counting MSTs | Only the complexity | The solution (matrix-tree theorem + Euclid-style elimination) is supplementary | Missing |
| 18 | W10 p1 | "Matching is maximal ⇔ no augmenting paths" | Should be maximum (Berge's theorem) | Terminology |

---

## 13. Summary and Further Study

### 13.1 Key Points of the Course

1. **Search**: the "choose → recurse → undo" pattern of DFS backtracking; BFS for shortest unweighted step counts; reverse BFS to precompute a whole state space; Dancing Links as backtracking accelerated by cross-linked lists.
2. **Modelling**: "decisions are rows, constraints are columns" for exact cover; reducing problems to shortest paths, MST, arborescences, bipartite matching, and range problems.
3. **Data structures**: DSU (plain / weighted / relation), segment trees (lazy tags, walking down the tree, affine tags), binary lifting LCA (as a tool).
4. **Graph theory**: three shortest-path algorithms, MST and its variants (second-best, counting, free edge), minimum arborescence, Tarjan's bridges and 2-edge connectivity, maximum bipartite matching.

### 13.2 Complexity Cheat Sheet

| Algorithm / data structure | Time complexity | Source |
|---|---|---|
| Irregular board backtracking | $O({}^nP_k)$ | W1 |
| Change DP (Q1) | $O(\sum W\cdot(\lvert D\rvert+\lvert W\rvert))$ | W1 |
| Change greedy (Q2) | $O(\lvert D\rvert+\lvert W\rvert)$ | W1 |
| Brute-force exact cover | $O(2^N\cdot MN)$ | W3 |
| Dijkstra (heap) | $O((V+E)\log V)$ | W4 |
| Bellman-Ford | $O(VE)$ | W4 |
| Floyd-Warshall | $O(V^3)$ (supplement) | W4 |
| Offline edge deletion (reverse DSU) | $O(V+E+Q)$ (times an $\alpha$ factor) | W5 |
| Second-best MST (binary lifting LCA) | $O(E\log V)$ | W6 |
| Truck History (Prim on a complete graph) | $O(N^2)$ | W6 (supplementary correction) |
| Single segment tree operation | $O(\log n)$ | W7 |
| Path maximum precomputation | $O(V^2)$ | W8 |
| Chu–Liu/Edmonds | $O(mn)$ | W8 |
| Counting MSTs | $O(M\log M+N^3\log P)$ | W8 |
| Tarjan's bridges | $O(V+E)$ | W9 |
| Kuhn's algorithm | $O(VE)$ | W10 |
| Important cells (delete each edge and rerun) | $O(N^4)$ | W10 |
| Rook placement with walls | $O(n^4)$ | W10 |

### 13.3 Suggestions for Further Study

> 📌 **Everything below is a supplementary suggestion, not course content.**

1. **Implement things yourself**: DLX, Chu–Liu/Edmonds, Tarjan, Kuhn, and the lazy segment tree are the parts of this course with the most code and the most detail. Try writing each one without looking at the notes, then check it against the samples in this document.
2. **Work through each item in the errata table**, especially the weighted DSU merge formula and the "star graph" conclusion for Truck History, to deepen your understanding of the definitions.
3. **Natural next steps after this course**:
   - Connectivity: biconnected components and articulation points, strongly connected components in directed graphs (Tarjan SCC), all within the same ord/low framework as W9.
   - Matching: Hopcroft–Karp ($O(E\sqrt V)$), Kőnig's theorem (minimum vertex cover = maximum matching), network flow (max flow / min cut).
   - Trees: a full binary lifting LCA implementation, heavy-light decomposition (extending W7's DFS-order idea to paths).
   - DP: this course has little DP, so study knapsack, interval DP and bitmask DP systematically.
4. **Python contest tips**: recursion depth (`sys.setrecursionlimit`, or rewrite with an explicit stack), fast input via `sys.stdin`, the walrus operator `:=`, and `nonlocal`. All of these appear in the class code.
