Here you can see a comparison between our Java project and this Python project.
Both Java and Python are implementing a directed weighted graph and the same graph's algorithms.

### Java

|                  | Building graph | centerPoint  | isConnected  |
| ---------------- |:--------------:| ------------:| ------------:|
| 10 vertices      | 1 ms           | 189 ms       | 120 ms       |
| 100 vertices     | 1 ms           | 402 ms       | 139 ms       |
| 1,000 vertices   | 50 ms          | 4 min 49 sec | 413 ms       |
| 10,000 vertices  | 1 sec 964 ms   | timeout      | 46 sec 409 ms|
| 100,000 vertices | 2 sec 456 ms   | timeout      | timeout      |

### Python

|                  | Building graph | centerPoint  | isConnected  |
| ---------------- |:--------------:| ------------:| ------------:|
| 10 vertices      | 0 ms           | 2 ms         | 0 ms         |
| 100 vertices     | 2 ms           | 20 ms        | 1 ms         |
| 1,000 vertices   | 30 ms          | 1 min 49 sec | 34 ms        |
| 10,000 vertices  | 299 ms         | *            | *            |
| 100,000 vertices | 549 ms         | *            | *            |

"*" - RecursionError: maximum recursion depth exceeded

As seen clearly, the python program is significantly more efficient.
On the other hand, the python's limitation reflecs when dealing with graphs with over 900 vertices. When python detects a recursive function that executes more than a particular number of iterations (usually 997), a RecursionError will appear on next iteration.
This is because Python limits the depth of a recursion algorithm. This refers to how many times the function can call itself.
Our program uses a recursive function on the centerPoint and isConnected algorithms, and in cases with 10,000 vertices graph the program cannot calculate this functions.
   