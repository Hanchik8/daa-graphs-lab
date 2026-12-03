Task 3: Course Schedule (LeetCode 207)

Problem link and summary

Problem link: https://leetcode.com/problems/course-schedule/

There are numCourses courses labeled from 0 to numCourses - 1, along with a list of prerequisite pairs [a, b]. A pair [a, b] means you must complete course b before taking course a. We need to return true if it is possible to finish all courses, and false otherwise.


Graph model

Each course from 0 to V - 1 (where V = numCourses) is a vertex in a directed graph. Each prerequisite pair [a, b] in prerequisites (total E pairs) is a directed edge.

Edge direction: if course b is required before course a, we draw a directed edge b -> a. This direction means b unlocks a, and the in-degree of vertex a counts how many prerequisites course a is still waiting on before it can be taken.


Chosen algorithm and why it fits

I use Kahn's algorithm (BFS topological sort using in-degrees).

First we build an adjacency list for all edges b -> a and an inDegree array of size V. Any course with inDegree == 0 has no unmet prerequisites, so we put all of them in a queue. While the queue is not empty, we pop a course, increment a counter of taken courses, and reduce the in-degree of each neighbor by 1. Whenever a neighbor's in-degree drops to 0, all its prerequisites are now done, so we push it into the queue. At the end, we return taken == numCourses.

Why it fits: the problem directly asks whether a valid topological ordering of all V courses exists (equivalently, whether the directed graph has no cycle). Kahn's algorithm simulates taking available courses in order, is completely iterative (no recursion depth issues), and detects cycles cleanly in O(V + E). Another valid approach is 3-state DFS (unvisited, visiting, visited) checking for back edges.


Step-by-step worked trace and diagram

![Task 3 Course Schedule diagram](images/IMG_20261202_181134.jpg)

Example 1 - Possible schedule (acyclic):  
numCourses = 4, prerequisites = [[1, 0], [2, 0], [3, 1], [3, 2]].  
Edges (b -> a): 0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3.  
Initial inDegree: 0:0, 1:1, 2:1, 3:2.  
Initial queue (inDegree == 0): [0]. taken = 0.  
Pop 0 (taken = 1): decrease inDegree[1] to 0 (push 1), decrease inDegree[2] to 0 (push 2). Queue: [1, 2].  
Pop 1 (taken = 2): decrease inDegree[3] from 2 to 1. Queue: [2].  
Pop 2 (taken = 3): decrease inDegree[3] from 1 to 0 (push 3). Queue: [3].  
Pop 3 (taken = 4): no outgoing edges. Queue: [].  
taken == 4 == numCourses -> returns true (valid order: 0, 1, 2, 3).

Example 2 - Impossible schedule (contains a cycle):  
numCourses = 4, prerequisites = [[1, 0], [2, 1], [3, 2], [1, 3]].  
Edges (b -> a): 0 -> 1, 1 -> 2, 2 -> 3, 3 -> 1 (cycle 1 -> 2 -> 3 -> 1).  
Initial inDegree: 0:0, 1:2, 2:1, 3:1.  
Initial queue (inDegree == 0): [0]. taken = 0.  
Pop 0 (taken = 1): decrease inDegree[1] from 2 to 1. Since inDegree[1] is still 1 (waiting on course 3), nothing is pushed. Queue: [].  
The queue is now empty, while taken = 1 < 4. Courses 1, 2, and 3 are stuck with non-zero in-degrees (1, 1, 1), which detects the directed cycle -> returns false.


Correctness explanation

Why a directed cycle makes completion impossible:  
Suppose courses c1 -> c2 -> ... -> ck -> c1 form a directed cycle. That means c1 must finish before c2, c2 before c3, ..., and ck before c1. No course on this cycle can be the first one taken, because whichever one you try to take first still requires another unfinished course from the same cycle. So completing all courses is impossible.

Why Kahn's algorithm is correct:  
Every course pushed into the queue has in-degree 0, meaning all of its prerequisites have already been popped and counted.  
If the graph has no directed cycle (it is a DAG), any non-empty subset of remaining courses must contain at least one course with no incoming edge from inside the subset (otherwise walking backward along incoming edges would eventually repeat a vertex and form a cycle). Therefore, as long as unvisited courses remain, at least one reaches in-degree 0 and enters the queue, so all V courses are processed and taken == V (returns true).  
Conversely, if the graph contains a directed cycle, no vertex in the cycle can ever have all of its prerequisites popped first, so no vertex in the cycle ever reaches in-degree 0. At least those cycle vertices are never enqueued, so taken < V (returns false).


Time and space complexity

Let V be the number of courses (numCourses) and E be the number of prerequisites.

Time complexity: O(V + E).  
Creating the adjacency list takes O(V). Reading all prerequisite pairs and updating in-degrees takes O(E). Scanning inDegree to fill the initial queue takes O(V). During BFS, each vertex is enqueued and dequeued at most once (O(V)), and each directed edge in adj is traversed at most once when its source vertex is popped (O(E)). Total time is O(V + E).

Auxiliary space complexity: O(V + E).  
The adjacency list stores V lists and E directed edges, taking O(V + E) space. The inDegree array takes O(V) space, and the queue holds at most V vertices (O(V)). Total auxiliary space is O(V + E).


Edge cases and tests

Test 1 - Acyclic diamond (numCourses = 4, [[1,0],[2,0],[3,1],[3,2]]): expected true.  
Test 2 - Entry node leading into a cycle (numCourses = 4, [[1,0],[2,1],[3,2],[1,3]]): expected false.  
Test 3 - Simple 2-course cycle (numCourses = 2, [[1,0],[0,1]]): expected false.  
Test 4 - No prerequisites (numCourses = 5, []): all courses have in-degree 0, expected true.  
Test 5 - Single course with no prerequisites (numCourses = 1, []): expected true.  
Test 6 - Self-loop (numCourses = 2, [[0,0]]): course 0 depends on itself (inDegree[0] = 1), expected false.  
Test 7 - Disconnected graph where one component is valid and another has a cycle (numCourses = 4, [[1,0],[3,2],[2,3]]): expected false.


LeetCode Accepted evidence and video link

Source code: CourseSchedule.java

LeetCode Accepted screenshot:

![Task 3 LeetCode Accepted](images/Screenshot_2026-12-03_205718.jpg)

Screen-sharing video (3-5 min): https://drive.google.com/file/d/1YZgLvRyGu_3qgl4xsmn_GhyFJBTtlu6O/view?usp=sharing
