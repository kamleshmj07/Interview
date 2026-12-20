# Concurrency & Multithreading

*Multithreading was listed as a topic at: Visible Alpha*

See also: [GIL, threads vs processes vs asyncio in Python](../Python/Core_Python_and_OOPs.md#12-files-exceptions-and-concurrency), [C# concurrent collections](../C%23%20.Net/CSharp.md#11-more-collections--linq), [WCF concurrency](../C%23%20.Net/WCF.md#7-more-wcf-questions), [database deadlocks](../SQL/SQL_Theory_and_Practical.md#12-deadlocks-and-prevention).

---

## 1. Basics

### Q: What is concurrency, and why is it important?
- **Concurrency**: several tasks make progress during the same period, possibly by taking turns on one CPU.
- **Parallelism**: several tasks run at the same instant, on several cores.
- It matters because it keeps applications responsive, uses waiting time (I/O) for other work, serves many users at once, and uses all CPU cores.

### Q: Process vs thread. Which is better?

| Process | Thread |
|---|---|
| A running program with its own memory | A unit of execution inside a process |
| Isolated: a crash does not affect other processes | Shares memory: a crash can bring down the whole process |
| Slow to create and switch | Light and fast to create and switch |
| Communicates through IPC (pipes, sockets, queues) | Communicates through shared memory, so needs synchronisation |

- **Neither is better**: use threads for I/O-bound work and shared data; use processes for isolation and, in Python, for CPU-bound work (because of the GIL).

### Q: Synchronous vs asynchronous operations
- **Synchronous**: the caller waits until the operation finishes before continuing.
- **Asynchronous**: the caller starts the operation, continues with other work, and gets the result later through a callback, promise or `await`.
- Asynchronous code suits I/O such as API calls, database queries and files. It does **not** make CPU-heavy code faster.
```python
import asyncio
import time

async def fetch(name):
    await asyncio.sleep(0.2)      # stands for a network call
    return name

async def main():
    start = time.perf_counter()
    results = await asyncio.gather(fetch("a"), fetch("b"), fetch("c"))
    print(results)                                # ['a', 'b', 'c']
    print(time.perf_counter() - start < 0.5)      # True

asyncio.run(main())    # about 0.2 s in total, not 0.6 s
```

---

## 2. Thread Safety

### Q: What is thread safety, and how do you achieve it?
- Code is thread-safe if it works correctly when several threads run it at the same time.
- The main danger is a **race condition**: the result depends on timing. `count += 1` is really read, add, write, so two threads can overwrite each other's update.
- Techniques:
  - **Locks / mutexes** around the critical section (`lock` in C#, `threading.Lock` in Python)
  - **Immutable** objects: nothing to corrupt
  - **No shared state**: local variables, thread-local storage, message queues
  - **Atomic operations** (`Interlocked.Increment` in C#)
  - **Thread-safe collections** (`ConcurrentDictionary`, `queue.Queue`)
```python
import threading

class Counter:
    def __init__(self):
        self.value = 0
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:          # only one thread at a time
            self.value += 1

counter = Counter()

def work():
    for _ in range(10_000):
        counter.increment()

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter.value)  # 40000
```

### Q: What is a deadlock, and how can it be prevented?
- Two or more threads wait for each other forever. Example: thread 1 holds lock A and wants B, while thread 2 holds B and wants A.
- All four conditions must hold; breaking any one prevents it:
  1. **Mutual exclusion**: a resource is held by one thread at a time.
  2. **Hold and wait**: a thread holds one resource while waiting for another.
  3. **No preemption**: a resource cannot be taken away.
  4. **Circular wait**: a closed chain of waiting threads.
- Prevention:
  - Always take locks in the **same order** (the most practical fix).
  - Use timeouts (`Monitor.TryEnter`, `lock.acquire(timeout=...)`).
  - Hold locks briefly, avoid nested locks, and never call unknown code while holding one.

---

## 3. Coordinating Threads

### Q: `wait()`, `notify()` and `notifyAll()`
- Java methods for threads to signal each other through an object's monitor. They must be called while holding its lock.
  - `wait()`: releases the lock and sleeps until notified.
  - `notify()`: wakes **one** waiting thread.
  - `notifyAll()`: wakes **all** of them; they then compete for the lock.
- Always call `wait()` in a **loop** that rechecks the condition, because a thread can wake up without it being true.
- Equivalents: C# `Monitor.Wait`, `Monitor.Pulse`, `Monitor.PulseAll`; Python `threading.Condition`.

### Q: CountDownLatch vs CyclicBarrier

| CountDownLatch | CyclicBarrier |
|---|---|
| One or more threads wait until a count reaches zero | A group of threads wait for **each other** |
| Other threads call `countDown()` | Each thread calls `await()` |
| Single use | Reusable |
| Example: start the app after 3 services are ready | Example: workers finish phase 1 before any starts phase 2 |

- Equivalents: C# `CountdownEvent` and `Barrier`; Python `threading.Barrier`.

### Q: How do you make threads run in sequence?
- Simplest: start one, `join()` it, then start the next. If everything must run in order, you may not need threads at all.
- For alternating work, use signals. Here each thread waits for its turn:
```python
import threading

turns = [threading.Event() for _ in range(3)]
output = []

def worker(i):
    turns[i].wait()                   # wait for my turn
    output.append(f"T{i + 1}")
    if i + 1 < len(turns):
        turns[i + 1].set()            # wake the next thread

threads = [threading.Thread(target=worker, args=(i,)) for i in range(3)]
for t in reversed(threads): t.start()     # started in the wrong order on purpose
turns[0].set()
for t in threads: t.join()
print(output)  # ['T1', 'T2', 'T3']
```

### Q: Write a typical thread program (producer and consumer)
A thread-safe queue does the locking and waiting for you:
```python
import queue
import threading

jobs = queue.Queue(maxsize=2)     # the producer waits when it is full
done = []

def producer():
    for i in range(5):
        jobs.put(i)
    jobs.put(None)                # signals "no more work"

def consumer():
    while (item := jobs.get()) is not None:
        done.append(item * 10)

threads = [threading.Thread(target=producer), threading.Thread(target=consumer)]
for t in threads: t.start()
for t in threads: t.join()
print(done)  # [0, 10, 20, 30, 40]
```

### Q: Exceptions in threads
- An exception in a thread does not reach the code that started it.
- In Python, use `concurrent.futures`: `future.result()` raises the exception again. In C#, `await` the `Task`; in Java, use `Future.get()`.
