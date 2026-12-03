Task 1: Number of Islands (LeetCode 200)

Problem link and summary

Problem link: https://leetcode.com/problems/number-of-islands/

We are given an m by n 2D grid of characters where '1' stands for land and '0' stands for water. An island is a group of '1' cells connected horizontally or vertically (up, down, left, right), surrounded by water or the edges of the grid. The goal is to return the total number of separate islands.


Graph model

Each land cell (r, c) with grid[r][c] == '1' is a vertex in an undirected graph. Water cells ('0') are not vertices. There is an undirected edge between two land cells if they share a side: that means one cell is directly above, below, left, or right of the other.

We do not need to build an adjacency list or explicitly store all edges in memory. The grid itself already defines the graph implicitly. From any cell (r, c), we can find its at most 4 possible neighbors in O(1) time by checking (r + 1, c), (r - 1, c), (r, c + 1), and (r, c - 1), keeping only those inside the grid bounds that hold '1'.

Why diagonal cells are not connected: the problem defines islands using 4-directional adjacency only. Two land cells that only meet at a corner, like (1, 0) and (2, 1), do not share an edge. Because our direction array only moves up, down, left, and right, diagonal neighbors are never treated as adjacent and remain separate islands unless another horizontal or vertical path connects them.


Chosen algorithm and why it fits

Counting islands is the same as counting connected components in an undirected graph. I use iterative Depth-First Search (DFS) with an explicit stack (ArrayDeque) and a separate boolean visited array of size m by n.

Why it fits: whenever we discover an unvisited land cell, a single DFS traversal explores the entire connected component reachable from that cell and marks all of its cells visited. Using an explicit stack instead of recursive DFS avoids StackOverflowError in Java on a worst-case 300 by 300 single island (up to 90,000 cells deep). Keeping a separate visited array also avoids mutating the input grid. BFS with a queue would also work with the same O(m n) complexity.


Step-by-step worked trace and diagram

Consider this 4 by 5 grid (rows 0 to 3, columns 0 to 4):  
Row 0: 1 1 0 0 0  
Row 1: 1 0 0 1 1  
Row 2: 0 1 0 1 0  
Row 3: 0 0 0 0 0

![Task 1 Number of Islands diagram](images/IMG_20261202_180419.jpg)

Outer scan starts at (0, 0):  
(0, 0) is '1' and not visited -> count becomes 1.  
DFS #1 starts: mark (0, 0) visited, push (0, 0). Stack: [(0, 0)].  
Pop (0, 0): check 4 neighbors. (1, 0) is '1' -> mark visited, push (1, 0). (0, 1) is '1' -> mark visited, push (0, 1). Stack: [(0, 1), (1, 0)].  
Pop (0, 1): neighbors (1, 1)='0', (0, 2)='0', (0, 0) already visited. Stack: [(1, 0)].  
Pop (1, 0): neighbors (2, 0)='0', (0, 0) visited, (1, 1)='0'. Notice (2, 1) is diagonal to (1, 0), so it is NOT checked. Stack: [].  
DFS #1 finishes. Visited cells from this traversal: (0, 0), (0, 1), (1, 0).

Continuing the outer scan:  
(0, 1) is already visited -> skip.  
(0, 2), (0, 3), (0, 4) are '0' -> skip.  
(1, 0) is already visited -> skip.  
(1, 1), (1, 2) are '0' -> skip.  
(1, 3) is '1' and not visited -> count becomes 2. DFS #2 visits (1, 3), (1, 4), and (2, 3).  
(1, 4) is already visited -> skip.  
(2, 0) is '0' -> skip.  
(2, 1) is '1' and not visited -> count becomes 3. DFS #3 visits only (2, 1) because all 4 of its orthogonal neighbors are '0'.  
All remaining cells are either '0' or already visited.

Final answer: 3 islands.


Correctness explanation

Why the algorithm counts each island exactly once:  
Every island is a maximal connected component of land cells. The double for loop scans every cell (r, c) in the grid. The first time the loop encounters any cell belonging to a particular island, that cell has visited[r][c] == false, so count increases by 1 and DFS starts from that cell. Because DFS visits every vertex reachable through 4-directional land edges, every single cell of that island gets marked visited before the outer loop moves on. Therefore, when the outer loop later reaches any other cell of the same island, visited[r][c] is already true and it is skipped, so no island is ever counted twice. At the same time, DFS only crosses land-to-land edges, so it can never jump across water into a different island, which guarantees no island is skipped either.


Time and space complexity

Let m be the number of rows and n be the number of columns.

Time complexity: O(m n).  
The outer loops check every cell once (m n steps). Each land cell is marked visited before being pushed onto the stack, so every cell is pushed and popped at most once. When a cell is popped, we check at most 4 fixed directions in O(1) time. Total work is proportional to m n, so time complexity is O(m n).

Auxiliary space complexity: O(m n).  
The boolean visited matrix takes O(m n) space. In the worst case (a grid completely filled with '1'), the stack can also hold up to O(m n) cells. Together, auxiliary space is O(m n).


Edge cases and tests

Test 1 - Multiple islands with diagonal touch (the 4x5 grid above): expected 3.  
Test 2 - All-water grid (3x3 of all '0'): no DFS ever starts, expected 0.  
Test 3 - Single large island (all '1', tested on 4x4 and 300x300): DFS visits all cells in one run without stack overflow, expected 1.  
Test 4 - Diagonal checkerboard ([[1,0],[0,1]]): diagonals are not connected, expected 2.  
Test 5 - Single cell land ([['1']]) and single cell water ([['0']]): expected 1 and 0.


LeetCode Accepted evidence and video link

Source code: NumberOfIslands.java

LeetCode Accepted screenshot:

![Task 1 LeetCode Accepted](images/Screenshot_2026-12-03_205441.jpg)

Screen-sharing video (3-5 min): https://drive.google.com/file/d/1Mp6EXTW9MeZVqdj9uOLcf-zZIWOE3tKy/view?usp=sharing
