# Data Structures & Algorithms: Basics

Solved problems: [Coding_Problems.md](Coding_Problems.md). Python collections and their Big O: [Core_Python_and_OOPs.md](../Python/Core_Python_and_OOPs.md#2-data-types-and-collections).

---

## 1. Concepts

### Q: What is a data structure?
- A way of organising and storing data so it can be used efficiently. General types include arrays, files, linked lists, stacks, queues, trees and graphs.
- **Linear**: elements are accessed in sequential order, but need not be stored sequentially in memory (arrays, linked lists, stacks, queues).
- **Non-linear**: elements are stored and accessed in a non-linear order (trees, graphs).

### Q: What is an Abstract Data Type (ADT)?
- A definition of **what** a structure does, not how. It has two parts:
  1. Declaration of data
  2. Declaration of operations
- Example: a *stack* is an ADT (push, pop, peek). It can be implemented with an array or a linked list.

### Q: What is an algorithm?
- Step-by-step, unambiguous instructions to solve a given problem.
- Judged mainly on **correctness** and **efficiency**.

---

## 2. Complexity

### Q: What is time and space complexity?
- **Time complexity**: how the number of operations grows with the input size. It is not the time in seconds.
- **Space complexity**: how the extra memory grows with the input size.
- There is often a trade-off, e.g. a hash map uses O(n) memory to cut a search from O(n²) to O(n).

### Q: What is running time analysis?
- Determining how processing time increases as the input size increases. Running time is a function of the input size, *f(n)*.
- Common measures of input size:
  - size of an array
  - polynomial degree
  - number of elements in a matrix
  - number of bits in the binary representation of the input
  - vertices and edges in a graph

### Q: What is the rate of growth?
- The rate at which running time increases as a function of the input.
- Only the fastest-growing term matters: in `n^4 + 2n^2 + 100n + 50`, it is `n^4`, so the complexity is O(n⁴). Constants are dropped too.
- **Big O** is an upper bound, **Omega (Ω)** a lower bound, and **Theta (Θ)** a tight bound.

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array access by index, hash lookup (average) |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Scan a list |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Two nested loops |
| O(2ⁿ) | Exponential | Naive recursive Fibonacci, all subsets |
| O(n!) | Factorial | All permutations |

### Q: What are the different programming (problem-solving) approaches?

| Approach | Idea | Example |
|---|---|---|
| Brute force | Try every possibility | Check all pairs |
| Recursion | Solve smaller versions of the same problem | Tower of Hanoi |
| Divide and conquer | Split, solve parts independently, combine | Merge sort |
| Dynamic programming | Store answers of overlapping subproblems | Coin change |
| Greedy | Take the best local choice each time | Interval scheduling |
| Backtracking | Build step by step, undo bad choices | N-Queens, Sudoku |
| Two pointers / sliding window | Move indexes through a sequence | Palindrome check |

**Top-down** starts from the main problem and breaks it into parts (recursion + memoisation in dynamic programming). **Bottom-up** solves the smallest parts first and builds up (tabulation).

### Q: What is dynamic programming?
*Asked at: Versor, AQR Capital*
- Used when a problem has **overlapping subproblems** and **optimal substructure** (the best answer is built from the best answers of its parts).
- Steps: define the state → write the recurrence → set base cases → choose top-down or bottom-up.
- Example: [coin change](Coding_Problems.md#q-coin-array-and-total-amount-coin-change).

---

## 3. Data Structures

| Structure | Access | Search | Insert | Delete | Typical use |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | Fixed data, fast access by index |
| Linked list | O(n) | O(n) | O(1) at a known node | O(1) at a known node* | Frequent inserts and deletes |
| Stack | O(n) | O(n) | O(1) | O(1) | Undo, call stack, bracket matching |
| Queue | O(n) | O(n) | O(1) | O(1) | Task scheduling, BFS |
| Hash table (average) | – | O(1) | O(1) | O(1) | Lookups, counting, caching |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) | Sorted data, range queries |
| Heap | O(1) top only | O(n) | O(log n) | O(log n) top | Priority queue, top K |

\* In a doubly linked list. A singly linked list also needs the previous node.

### Q: Array vs linked list
- **Array**: contiguous memory, O(1) access by index, cache-friendly; inserting in the middle shifts elements.
- **Linked list**: nodes scattered in memory, connected by pointers; cheap insert and delete, but no random access and extra memory for pointers.

### Q: Implement a doubly linked list
Each node points to both the previous and the next node, so it can be walked in both directions, and a known node is removed in O(1).
```python
class Node:
    def __init__(self, value):
        self.value = value
        self.prev = self.next = None

class DoublyLinkedList:
    def __init__(self):
        self.head = self.tail = None

    def append(self, value):
        node = Node(value)
        if self.tail is None:
            self.head = self.tail = node
        else:
            node.prev, self.tail.next = self.tail, node
            self.tail = node
        return node

    def remove(self, node):
        if node.prev: node.prev.next = node.next
        else:         self.head = node.next
        if node.next: node.next.prev = node.prev
        else:         self.tail = node.prev

    def __iter__(self):
        node = self.head
        while node:
            yield node.value
            node = node.next

items = DoublyLinkedList()
items.append(1)
middle = items.append(2)
items.append(3)
items.remove(middle)
print(list(items))  # [1, 3]
```

### Q: Stack vs queue
- **Stack**: last in, first out (LIFO). In Python, use a `list` with `append()` and `pop()`.
- **Queue**: first in, first out (FIFO). Use `collections.deque` with `append()` and `popleft()`.
- Class implementations: [Datastructures_01.md](../Python/From%20other%20Git%20Repos/Challenges/Datastructures_01.md)

### Q: How does a hash table work? Implement a HashMap-like structure
*Hash tables asked at: AQR Capital, Deloitte*
- A **hash function** turns the key into an index of an array of buckets.
- **Collision**: two keys get the same index. Solved by **chaining** (a list per bucket) or **open addressing** (look for the next free slot).
- When the **load factor** (items ÷ buckets) gets too high, the table grows and all keys are rehashed.
- Average O(1); worst case O(n) if everything collides.
```python
class HashMap:
    def __init__(self, size=8):
        self.buckets = [[] for _ in range(size)]
        self.count = 0

    def _bucket(self, key):
        return self.buckets[hash(key) % len(self.buckets)]

    def put(self, key, value):
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)     # update
                return
        bucket.append((key, value))
        self.count += 1
        if self.count > 0.75 * len(self.buckets):
            self._resize()

    def get(self, key, default=None):
        for k, v in self._bucket(key):
            if k == key:
                return v
        return default

    def _resize(self):
        items = [pair for bucket in self.buckets for pair in bucket]
        self.buckets = [[] for _ in range(2 * len(self.buckets))]
        for k, v in items:
            self._bucket(k).append((k, v))

m = HashMap(size=2)
for i in range(10):
    m.put(f"key{i}", i)
m.put("key3", 99)
print(m.get("key3"), m.get("key9"), m.get("missing"), m.count)  # 99 9 None 10
```

### Q: Binary search tree vs AVL tree. What are the advantages of AVL?
*Asked at: Visible Alpha*
- **BST**: left subtree < node < right subtree. Search, insert and delete take O(height): O(log n) when balanced, but **O(n)** if values arrive sorted, because the tree becomes a list.
- **AVL tree**: a self-balancing BST. The heights of the two subtrees of any node differ by at most 1; **rotations** restore this after inserts and deletes.
- Advantage of AVL: guaranteed O(log n). Cost: extra rotations and a stored height, so writes are slower.
- **Red-black trees** balance less strictly and need fewer rotations, so libraries often use them (C# `SortedDictionary`, Java `TreeMap`).

### Q: What are the types of tree traversal?
- **Depth-first**: in-order (left, node, right; gives sorted order for a BST), pre-order (node, left, right), post-order (left, right, node).
- **Breadth-first** (level order): level by level, using a queue.
- Code: [Coding_Problems.md](Coding_Problems.md#q-binary-tree-height-and-traversal)

---

## 4. Sorting and Searching

### Q: Explain the sorting algorithms and the idea behind each
*Asked at: Visible Alpha, Deloitte*

| Algorithm | Idea | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| Bubble | Swap neighbours until sorted | O(n²) | O(n²) | O(1) | Yes |
| Selection | Pick the smallest remaining item each time | O(n²) | O(n²) | O(1) | No |
| Insertion | Insert each item into the sorted left part | O(n²) | O(n²) | O(1) | Yes |
| Merge | Split in half, sort, merge | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | Partition around a pivot, sort each side | O(n log n) | O(n²) | O(log n) | No |
| Heap | Build a heap, remove the maximum repeatedly | O(n log n) | O(n log n) | O(1) | No |
| Counting | Count occurrences of each value (small range *k*) | O(n + k) | O(n + k) | O(k) | Yes, if written carefully |
| Timsort | Insertion + merge sort; used by Python and Java | O(n log n) | O(n log n) | O(n) | Yes |

**Stable** means that equal items keep their original order.

### Q: Which is the best sorting technique?
*Asked at: Deloitte*
- There is no single best; it depends on the data:
  - General in-memory data: **quick sort** (fast in practice) or the built-in sort.
  - Guaranteed O(n log n), stable, linked lists or data on disk: **merge sort**.
  - Small or nearly sorted data: **insertion sort**.
  - Small range of integers: **counting sort**, O(n).
  - Tight memory: **heap sort**.

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    return out + left[i:] + right[j:]

def quick_sort(a):
    if len(a) <= 1:
        return a
    pivot = a[len(a) // 2]
    return (quick_sort([x for x in a if x < pivot])
            + [x for x in a if x == pivot]
            + quick_sort([x for x in a if x > pivot]))

print(merge_sort([5, 2, 9, 1, 5]))  # [1, 2, 5, 5, 9]
print(quick_sort([5, 2, 9, 1, 5]))  # [1, 2, 5, 5, 9]
```

### Q: Binary search, and a variation
*Variation asked at: AQR Capital*
- Works on **sorted** data: halve the range each time, O(log n).
- Typical variations: first or last occurrence, insert position, search in a rotated array, searching on the answer.
```python
def binary_search(a, target):
    low, high = 0, len(a) - 1
    while low <= high:
        mid = (low + high) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

def first_occurrence(a, target):
    low, high = 0, len(a)
    while low < high:
        mid = (low + high) // 2
        if a[mid] < target:
            low = mid + 1
        else:
            high = mid
    return low if low < len(a) and a[low] == target else -1

print(binary_search([1, 3, 5, 7], 5))         # 2
print(first_occurrence([1, 2, 2, 2, 3], 2))   # 1
```
