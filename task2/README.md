Task 2: Rotting Oranges (LeetCode 994)

Problem link and summary

Problem link: https://leetcode.com/problems/rotting-oranges/

We are given an m by n grid where 0 means an empty cell, 1 means a fresh orange, and 2 means a rotten orange. Every minute, any fresh orange adjacent horizontally or vertically to a rotten orange becomes rotten too. We need to find the minimum number of minutes until no fresh orange remains, or return -1 if at least one fresh orange can never be reached.


Graph model

Every cell holding an orange (value 1 or 2) is a vertex in an unweighted undirected graph. Empty cells (0) are gaps with no vertex. There is an edge between two orange cells if they are adjacent up, down, left, or right. Each edge represents 1 minute of rotting spread. Just like in a grid traversal, edges are implicit and checked in O(1) using the 4 orthogonal directions.


Chosen algorithm and why it fits

I use Multi-Source Breadth-First Search (BFS) with a queue (ArrayDeque), processing the queue one level (one minute) at a time.

Why all initially rotten oranges must enter the queue before BFS begins:  
In the problem, rotting spreads simultaneously from every rotten orange at the exact same time. Putting all initial '2' cells into the queue before starting BFS places all of them at level 0 (minute 0). Then minute 1 processes all neighbors at distance 1 from any source, minute 2 processes distance 2, and so on. If we instead ran BFS from one rotten orange first and another later, the first BFS could reach a fresh orange in 5 minutes even though a second rotten orange was only 1 minute away, giving the wrong answer.


Step-by-step worked trace and diagram

Consider this 3 by 4 grid with two initially rotten oranges at (0, 0) and (2, 3):

t = 0:  
2 1 1 1  
0 1 0 1  
1 1 1 2  
Initial queue (frontier at minute 0): (0, 0), (2, 3). Fresh count = 8.

![Task 2 Rotting Oranges diagram](images/IMG_20261202_180752.jpg)

Minute 1 (process size = 2 cells from queue):  
Pop (0, 0) -> rots (0, 1).  
Pop (2, 3) -> rots (1, 3) and (2, 2).  
Grid at t = 1:  
2 2 1 1  
0 1 0 2  
1 1 2 2  
Queue after minute 1: (0, 1), (1, 3), (2, 2). Fresh count = 5.

Minute 2 (process size = 3 cells from queue):  
Pop (0, 1) -> rots (1, 1) and (0, 2).  
Pop (1, 3) -> rots (0, 3).  
Pop (2, 2) -> rots (2, 1).  
Grid at t = 2:  
2 2 2 2  
0 2 0 2  
1 2 2 2  
Queue after minute 2: (1, 1), (0, 2), (0, 3), (2, 1). Fresh count = 1.

Minute 3 (process size = 4 cells from queue):  
Pop (1, 1), (0, 2), (0, 3) -> no fresh neighbors left.  
Pop (2, 1) -> rots (2, 0).  
Grid at t = 3:  
2 2 2 2  
0 2 0 2  
2 2 2 2  
Queue after minute 3: (2, 0). Fresh count = 0.

Loop stops because fresh == 0. Minimum time = 3 minutes.


Correctness explanation

Why BFS yields the minimum time:  
Every step to an adjacent orange takes the exact same cost of 1 minute (an unweighted graph). Breadth-First Search explores vertices strictly in non-decreasing order of shortest-path distance from the starting set of vertices in the queue. Because all initially rotten oranges start in the queue at distance 0, the very first time a fresh orange is discovered is at level d = the minimum distance to its nearest initially rotten orange, which is the exact minute it rots. Marking a fresh orange as 2 right when we enqueue it guarantees it is never enqueued twice. Finally, the loop only increments minutes while fresh > 0, so once fresh hits 0 we stop immediately without counting an extra empty minute. If the queue runs empty while fresh > 0, those remaining oranges have no path to any rotten orange, so returning -1 is exact.


Time and space complexity

Let m be the number of rows and n be the number of columns.

Time complexity: O(m n).  
First we scan all m n cells once to count fresh oranges and enqueue all rotten ones. During BFS, each cell enters and leaves the queue at most once because fresh cells are turned into 2 as soon as they are enqueued, and each popped cell inspects at most 4 neighbors. Total time is O(m n).

Auxiliary space complexity: O(m n).  
In the worst case (for example, when almost the entire grid is initially rotten), the queue can hold up to O(m n) cell coordinates at once. No other grid-sized data structure is allocated.


Edge cases and tests

Test 1 - Multiple initially rotten oranges (the 3x4 grid above): expected 3.  
Test 2 - Standard single-source example ([[2,1,1],[1,1,0],[0,1,1]]): expected 4.  
Test 3 - Unreachable fresh orange separated by 0s ([[2,1,1],[0,1,1],[1,0,1]]): bottom-left orange can never rot, expected -1.  
Test 4 - No fresh oranges at all ([[0, 2]] or [[0, 0]]): fresh == 0 at start, returns immediately, expected 0.  
Test 5 - Fresh oranges with no rotten oranges ([[1, 1]]): queue is empty while fresh == 2, expected -1.


LeetCode Accepted evidence and video link

Source code: RottingOranges.java

LeetCode Accepted screenshot:

![Task 2 LeetCode Accepted](images/Screenshot_2026-12-03_205622.png)

Screen-sharing video (3-5 min): https://drive.google.com/file/d/1BiTwp_EWN32g6BbuVYauU7y0lzAmMZEw/view?usp=sharing
