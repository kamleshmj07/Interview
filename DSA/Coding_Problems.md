# Coding Problems

Problems collected from interviews and preparation notes, solved in Python. Theory: [DataStructures_Basics.md](DataStructures_Basics.md).

Solved elsewhere: [reverse vowels and merge intervals](../Python/Core_Python_and_OOPs.md#14-coding-programs), [pandas](../Python/Pandas_NumPy.md#4-coding-questions), [SQL](../SQL/SQL_Practice_Problems.md).

---

## 1. Warm-ups

### Q: Swap two numbers without a third variable
```python
a, b = 3, 7
a, b = b, a           # Pythonic
print(a, b)           # 7 3

a = a + b             # arithmetic version, works in any language
b = a - b
a = a - b
print(a, b)           # 3 7
```
In C# or Java the sum can overflow; XOR (`a ^= b; b ^= a; a ^= b;`) avoids that.

### Q: FizzBuzz
Multiples of 3 print Fizz, multiples of 5 print Buzz, multiples of both print FizzBuzz.
```python
def fizz_buzz(n):
    for i in range(1, n + 1):
        yield "Fizz" * (i % 3 == 0) + "Buzz" * (i % 5 == 0) or str(i)

print(" ".join(fizz_buzz(15)))  # 1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
```

### Q: Reverse a string and reverse a number
```python
def reverse_number(n):
    sign, n, result = (-1 if n < 0 else 1), abs(n), 0
    while n:
        n, digit = divmod(n, 10)
        result = result * 10 + digit
    return sign * result

print("hello"[::-1])           # olleh
print(reverse_number(-1230))   # -321
```

### Q: Check for a palindrome
```python
def is_palindrome(text):
    left, right = 0, len(text) - 1
    while left < right:
        if text[left] != text[right]:
            return False
        left, right = left + 1, right - 1
    return True

print(is_palindrome("madam"), is_palindrome("hello"))  # True False
```

### Q: Print your name with a recursive function
```python
def print_name(name, times):
    if times == 0:            # base case
        return
    print(name)
    print_name(name, times - 1)

print_name("Asha", 2)
```

### Q: Print a pattern
*The notes say only "write a C program, one pattern"; a pyramid is the usual one.*
```python
def pyramid(rows):
    return "\n".join(" " * (rows - i) + "*" * (2 * i - 1) for i in range(1, rows + 1))

print(pyramid(3))
```
```text
  *
 ***
*****
```

---

## 2. Arrays and Numbers

### Q: Reverse an array in place
```python
def reverse(a):
    i, j = 0, len(a) - 1
    while i < j:
        a[i], a[j] = a[j], a[i]
        i, j = i + 1, j - 1
    return a

print(reverse([1, 2, 3, 4]))  # [4, 3, 2, 1]
```

### Q: Find the missing number in a series
Numbers 1 to n with one missing. Compare the expected sum with the actual sum: O(n) time, O(1) space.
```python
def missing_number(a):
    n = len(a) + 1
    return n * (n + 1) // 2 - sum(a)

print(missing_number([1, 2, 4, 5]))  # 3
```

### Q: Find duplicates in an array in the fewest iterations
One pass with a set: O(n) time, O(n) space.
```python
def duplicates(a):
    seen, repeated = set(), set()
    for x in a:
        (repeated if x in seen else seen).add(x)
    return sorted(repeated)

print(duplicates([1, 3, 2, 3, 1, 1]))  # [1, 3]
```

### Q: Find the index where the sum of the numbers before it equals the sum after it
Keep a running left sum: O(n).
```python
def equilibrium_index(a):
    total, left = sum(a), 0
    for i, x in enumerate(a):
        if left == total - left - x:
            return i
        left += x
    return -1

print(equilibrium_index([1, 7, 3, 6, 5, 6]))  # 3
```

### Q: Moore's voting algorithm (majority element)
*Asked at: AQR Capital*

Find the element that appears **more than n/2 times**, in O(n) time and O(1) space. Each different element cancels one vote.
```python
def majority_element(a):
    candidate, votes = None, 0
    for x in a:
        if votes == 0:
            candidate = x
        votes += 1 if x == candidate else -1
    return candidate if a.count(candidate) > len(a) // 2 else None   # verify

print(majority_element([2, 2, 1, 1, 2, 2, 3]))  # 2
print(majority_element([1, 2, 3]))              # None
```

### Q: Find the contiguous part with the largest sum (Kadane's algorithm)
*Asked at: AQR Capital (noted as "substring with the largest sum")*
```python
def max_subarray(a):
    best = current = a[0]
    for x in a[1:]:
        current = max(x, current + x)   # extend, or start again here
        best = max(best, current)
    return best

print(max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # 6
```

### Q: Find the minimum difference in an unsorted list
*Asked at: Visible Alpha*

After sorting, the closest pair must be neighbours: O(n log n).
```python
def min_difference(a):
    a = sorted(a)
    return min(y - x for x, y in zip(a, a[1:]))

print(min_difference([30, 5, 20, 9]))  # 4
```

### Q: Find a, b, c in an array such that a² + b² = c²
*Asked at: Visible Alpha*

Sort the squares, fix the largest, and use two pointers: O(n²) instead of O(n³).
```python
def pythagorean_triplet(a):
    s = sorted(x * x for x in a)
    for k in range(len(s) - 1, 1, -1):
        i, j = 0, k - 1
        while i < j:
            total = s[i] + s[j]
            if total == s[k]:
                return tuple(round(v ** 0.5) for v in (s[i], s[j], s[k]))
            if total < s[k]:
                i += 1
            else:
                j -= 1
    return None

print(pythagorean_triplet([3, 1, 4, 6, 5]))  # (3, 4, 5)
```

### Q: Implement x^y without the built-in power function
*Asked at: AQR Capital*

Must be better than O(y). Square the base and halve the exponent: O(log y).
```python
def calculate_power(p, q):
    result = 1
    while q > 0:
        if q & 1:          # odd exponent
            result *= p
        p *= p
        q >>= 1
    return result

print(calculate_power(2, 3), calculate_power(3, 13))  # 8 1594323
```

### Q: Sort up to a million integers between 1 and 10, without a standard sort
*Asked at: AQR Capital*

The range is tiny, so use **counting sort**: O(n).
```python
def sort_integers(numbers):
    counts = [0] * 11
    for n in numbers:
        counts[n] += 1
    return [value for value in range(1, 11) for _ in range(counts[value])]

print(sort_integers([3, 1, 4, 1, 5, 9, 2, 6, 5]))  # [1, 1, 2, 3, 4, 5, 5, 6, 9]
```

### Q: Return the binary string representation of an integer
*Asked at: AQR Capital*
```python
def to_binary(n):
    if n == 0:
        return "0"
    sign, n, digits = ("-" if n < 0 else ""), abs(n), []
    while n:
        n, bit = divmod(n, 2)
        digits.append(str(bit))
    return sign + "".join(reversed(digits))

print(to_binary(10), to_binary(0))  # 1010 0
```

### Q: Find the prime factors of a number
*Asked at: Deloitte (in C, "using the concept of probability")*

Trial division up to √n:
```python
def prime_factors(n):
    factors, d = [], 2
    while d * d <= n:
        while n % d == 0:
            factors.append(d)
            n //= d
        d += 1
    if n > 1:
        factors.append(n)
    return factors

print(prime_factors(360))  # [2, 2, 2, 3, 3, 5]
```
The probabilistic methods are **Pollard's rho** (finds a factor using random sequences) and **Miller–Rabin** (tests whether a number is probably prime). They are used for very large numbers.

### Q: Coin array and total amount (coin change)
*Asked at: Versor*

Fewest coins that make the amount. Dynamic programming: O(amount × coins). Greedy fails here: for coins 1, 3, 4 and amount 6 it gives 4+1+1 instead of 3+3.
```python
def min_coins(coins, amount):
    best = [0] + [float("inf")] * amount
    for total in range(1, amount + 1):
        for coin in coins:
            if coin <= total:
                best[total] = min(best[total], best[total - coin] + 1)
    return best[amount] if best[amount] != float("inf") else -1

def count_ways(coins, amount):
    ways = [1] + [0] * amount
    for coin in coins:                       # coins outside: order doesn't matter
        for total in range(coin, amount + 1):
            ways[total] += ways[total - coin]
    return ways[amount]

print(min_coins([1, 3, 4], 6))   # 2
print(count_ways([1, 2, 5], 5))  # 4
```

---

## 3. Strings and Hash Maps

### Q: Find the most frequent character
If two characters have the same count, return the one with the smallest ASCII value. `AAAAfghaaaa` → `A`.
```python
from collections import Counter

def most_frequent(text):
    counts = Counter(text)
    return min(counts, key=lambda ch: (-counts[ch], ch))

print(most_frequent("AAAAfghaaaa"))  # A
```

### Q: Find unique key-value pairs in a map
*The notes give no details; taken here as "pairs whose value appears only once".*
```python
from collections import Counter

def unique_pairs(d):
    counts = Counter(d.values())
    return {k: v for k, v in d.items() if counts[v] == 1}

print(unique_pairs({"a": 1, "b": 2, "c": 1}))  # {'b': 2}
```

### Q: Longest palindrome in a string
*Asked at: AQR Capital*

Expand around every centre (odd and even length): O(n²) time, O(1) extra space.
```python
def longest_palindrome(s):
    best = ""
    for centre in range(len(s)):
        for left, right in ((centre, centre), (centre, centre + 1)):
            while left >= 0 and right < len(s) and s[left] == s[right]:
                left, right = left - 1, right + 1
            if right - left - 1 > len(best):
                best = s[left + 1:right]
    return best

print(longest_palindrome("forgeeksskeegfor"))  # geeksskeeg
```

### Q: Split a string into segments of letters and digits, and sort each segment
*Asked at: AQR Capital*

`AZQF013452BAB` → `AFQZ012345ABB`
```python
from itertools import groupby

def sort_segments(s):
    return "".join("".join(sorted(group)) for _, group in groupby(s, key=str.isdigit))

print(sort_segments("AZQF013452BAB"))  # AFQZ012345ABB
```

---

## 4. Linked Lists and Trees

### Q: Reverse a linked list
*Asked at: Visible Alpha*

Turn each pointer around while walking: O(n) time, O(1) space.
```python
class Node:
    def __init__(self, value, next=None):
        self.value, self.next = value, next

def reverse_list(head):
    previous = None
    while head:
        head.next, previous, head = previous, head, head.next
    return previous

node = reverse_list(Node(1, Node(2, Node(3))))
values = []
while node:
    values.append(node.value)
    node = node.next
print(values)  # [3, 2, 1]
```

### Q: Binary tree height and traversal
*Asked at: AQR Capital (noted as "binary tree length")*
```python
from collections import deque

class Tree:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right

def height(node):
    return 0 if node is None else 1 + max(height(node.left), height(node.right))

def in_order(node):
    return [] if node is None else in_order(node.left) + [node.value] + in_order(node.right)

def level_order(root):
    out, queue = [], deque([root] if root else [])
    while queue:
        node = queue.popleft()
        out.append(node.value)
        queue.extend(child for child in (node.left, node.right) if child)
    return out

root = Tree(4, Tree(2, Tree(1), Tree(3)), Tree(6))
print(height(root))       # 3
print(in_order(root))     # [1, 2, 3, 4, 6]
print(level_order(root))  # [4, 2, 6, 1, 3]
```

### Q: Lowest common ancestor in a binary search tree
*Asked at: Visible Alpha*

Walk down from the root. The first node whose value lies between the two is the answer: O(height).
```python
class Tree:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right

def lowest_common_ancestor(node, p, q):
    while node:
        if p < node.value and q < node.value:
            node = node.left
        elif p > node.value and q > node.value:
            node = node.right
        else:
            return node.value

root = Tree(8, Tree(3, Tree(1), Tree(6)), Tree(10))
print(lowest_common_ancestor(root, 1, 6), lowest_common_ancestor(root, 6, 10))  # 3 8
```

### Q: Mirror a given tree
*Asked at: Visible Alpha*
```python
class Tree:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right

def mirror(node):
    if node:
        node.left, node.right = mirror(node.right), mirror(node.left)
    return node

root = mirror(Tree(1, Tree(2), Tree(3)))
print(root.left.value, root.right.value)  # 3 2
```

---

## 5. Matrices and Graphs

### Q: Print a matrix in spiral form
*Asked at: Visible Alpha*

Take the top row, then rotate the rest anticlockwise and repeat.
```python
def spiral(matrix):
    rows, out = [list(r) for r in matrix], []
    while rows:
        out += rows.pop(0)
        rows = [list(r) for r in zip(*rows)][::-1]
    return out

print(spiral([[1, 2, 3], [4, 5, 6], [7, 8, 9]]))  # [1, 2, 3, 6, 9, 8, 7, 4, 5]
```

### Q: Find the numbers common to all rows of an N×N matrix
*Asked at: Visible Alpha*

Intersect the rows as sets: O(N²).
```python
def common_in_rows(matrix):
    return sorted(set(matrix[0]).intersection(*matrix[1:]))

print(common_in_rows([[1, 2, 3], [3, 2, 5], [2, 3, 9]]))  # [2, 3]
```

### Q: Reach a black dot on a white screen by the shortest path
*Asked at: Visible Alpha*
- **Empty screen, dot position known**: no search is needed. The distance is `|dx| + |dy|` with four directions, or `max(|dx|, |dy|)` if diagonal moves are allowed.
- **With obstacles, or an unknown position**: use **breadth-first search (BFS)**. It explores in rings, so the first time it reaches the dot is the shortest path: O(rows × columns).
- If moves have different costs, use Dijkstra or A*.
```python
from collections import deque

def shortest_path(grid, start):
    """0 = white, 1 = black dot, # = obstacle"""
    rows, cols = len(grid), len(grid[0])
    queue, seen = deque([(start, 0)]), {start}
    while queue:
        (r, c), steps = queue.popleft()
        if grid[r][c] == "1":
            return steps
        for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] != "#" and (nr, nc) not in seen:
                seen.add((nr, nc))
                queue.append(((nr, nc), steps + 1))
    return -1

print(shortest_path(["000", "##0", "100"], (0, 0)))  # 6
```

### Q: Rotten tomatoes (rotting oranges)
*A variant was asked at: AQR Capital*

Each minute, every rotten item (2) spoils its fresh neighbours (1). How long until all are rotten? **Multi-source BFS**: start with every rotten item in the queue.
```python
from collections import deque

def minutes_to_rot(grid):
    grid = [row[:] for row in grid]
    rows, cols = len(grid), len(grid[0])
    cells = [(r, c) for r in range(rows) for c in range(cols)]
    queue = deque((r, c, 0) for r, c in cells if grid[r][c] == 2)
    fresh = sum(grid[r][c] == 1 for r, c in cells)
    minutes = 0
    while queue:
        r, c, minutes = queue.popleft()
        for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 2
                fresh -= 1
                queue.append((nr, nc, minutes + 1))
    return minutes if fresh == 0 else -1

print(minutes_to_rot([[2, 1, 1], [1, 1, 0], [0, 1, 1]]))  # 4
print(minutes_to_rot([[2, 1, 1], [0, 1, 1], [1, 0, 1]]))  # -1
```

---

## 6. Recursion and Design

### Q: Tower of Hanoi
Move n disks from A to C, never placing a larger disk on a smaller one. Move n−1 disks to the spare peg, move the largest, then move the n−1 on top: 2ⁿ − 1 moves.
```python
def hanoi(n, source="A", target="C", spare="B"):
    if n == 0:
        return []
    return (hanoi(n - 1, source, spare, target)
            + [f"{source}->{target}"]
            + hanoi(n - 1, spare, target, source))

print(hanoi(2))       # ['A->B', 'A->C', 'B->C']
print(len(hanoi(5)))  # 31
```

### Q: Which data structure stores the URLs in a browser?
*Asked at: Visible Alpha*
- **Back and forward buttons**: two **stacks**. Visiting a page pushes onto *back* and clears *forward*. A doubly linked list with a current pointer also works.
- **URL suggestions while typing**: a **trie** (prefix tree).
- **Has this page been visited?**: a **hash set**.
```python
class Browser:
    def __init__(self, home):
        self.current, self.back_stack, self.forward_stack = home, [], []

    def visit(self, url):
        self.back_stack.append(self.current)
        self.current = url
        self.forward_stack.clear()

    def back(self):
        if self.back_stack:
            self.forward_stack.append(self.current)
            self.current = self.back_stack.pop()
        return self.current

    def forward(self):
        if self.forward_stack:
            self.back_stack.append(self.current)
            self.current = self.forward_stack.pop()
        return self.current

b = Browser("home")
b.visit("news"); b.visit("sports")
print(b.back(), b.back(), b.forward())  # news home news
```
