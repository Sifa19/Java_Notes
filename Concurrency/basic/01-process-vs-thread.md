
# **Process v/s Thread**

## **BRIEF:**

A **`process`** is an independent running program with its own memory, where as a **`thread`** is a single path of execution living inside a process.

Threads share the heap, static files and open files and each thread has its own stack - so they communicate quickly through memory but require locks or atomics to stay safe.

Processes share nothing by default, communication between processes happens across pipes, files, sockets or DBs. it is heavier but it isolates crashes.

Thread is suited for work with shared data or waiting; 
Use one thread for small or sequential work, multithreading for shared data or I/O waiting, and multiprocessing for crash isolation or scaling across machines.

---
Feature | Process | Thread
--- | --- | --- |
Memory | Its memory is completely isolated | It shares heap, static feilds and open files, and has its own stack|
Communication | Heavy - requires pipes, files, sockets or DBs | Fast as it communicates through shared memory.
Safety | High as it is isolated, one process chrashing doesnt affect the another | Needs locks or atomics to prevent race conditions.
Use | Isolation or scaling machines | shared data, I/O wating and using multiple CPU cores.
---

## **DEEP DIVE**

### Thread Memory
- **Shared Heap:** All thread inside a JVM share the heap and static feilds. 
- **Private Stack:** Every thread gets its own stack, so local primitive variables are perivate and needs no locks.

> [!CAUTION]
> Shared memory allows race conditions. An operation like `count++` is actually two steps (read, then write). If two threads overlap, both can read 0 and write 1, making the final value 1 instead of 2.

> [!TIP]
> If data is shared, make it atomic, lock it, or don't share it.

### Processes & Failure Isolation
- **Zero Default Sharing:** 
    Every process runs in its own completely seperate memory space. Even if a parent JVM and child JVM runs the same class, each gets its own copy of static fields - changing a value in child doesnt affect the parent. 
    
    Because processes can't read each other's memory directly, data must be encoded (converted to bytes/text) and sent across a boundary (via pipes, files, sockets, or HTTP). This is slower than threads sharing a heap, but it guarantees crash isolation.

- **Crash Isolation:** 
An uncaught exception on a worker thread terminates only that thread; main and the JVM keep running. A child process crashing (e.g., exiting with status 3) does not affect the parent process.
Calling System.exit() on any thread immediately kills the entire process (including main), because all threads live and die with their process.

### Single Thread vs. Multithreading vs. Multiprocessing
- **Single Thread:** Runs one tasks at a time in order. Zero locking bugs, but one slow operations blocks everything behind it.

- **Multithreading:** A single program (process) runs multiple threads concurrently, where each thread is an independent path of execution through the code.

    - **I/O-Bound Work (Waiting on Network/Disk):** Tasks spend most of their time waiting (e.g., DB queries, API calls, file reads). While one thread waits, the CPU switches to another—so multithreading boosts throughput even on a single CPU core.

    - **CPU-Bound Work (Heavy Computing):** Tasks keep the CPU continuously busy (e.g., math, sorting, image processing). Speed scales only up to the number of CPU cores; adding more threads just causes context switching (taking turns) and overhead.

    - **Correctness (Split-Independence):** The final result must be identical regardless of how many threads run or in what order they finish. Speed means nothing if concurrent updates corrupt the answer.
- **Multiprocessing:** Heavier to start and slower to communicate, but provides strict isolation. Unlike standard CPython (which has a Global Interpreter Lock forcing developers to use multiprocessing for CPU parallelism), Java threads run in true parallel across cores—so Java services use threads for speed and multiple processes for isolation or horizontal scaling.

### Common Interview Follow-Ups

**Is the JVM a process or a thread?**
    <details>
    <summary>answer</summary>
    A process. Each java command launches one OS process containing your main thread, your worker threads, and JVM system threads (like GC and the JIT compiler).
    </details>

**Is a local variable always thread-safe?**
    <details>
    <summary>answer</summary>
    The variable reference on the stack is safe, but the object it points to on the heap may not be. Only local primitives or objects unreachable by other threads are inherently safe.
    </details>

**How do two Java processes communicate?**
    <details>
    <summary>answer</summary>
    Through external channels: pipes (child stdout), sockets/HTTP, files, shared databases, or message brokers. Memory-mapped files (FileChannel) are the closest to shared memory, though cross-process visibility isn't strictly guaranteed.
    </details>
    
**How many threads should a thread pool have?**
    <details>
    <summary>answer</summary>
    CPU-bound: Roughly equal to the number of CPU cores.

    I/O-bound: Start with $\text{cores} \times (1 + \frac{\text{wait time}}{\text{compute time}})$, then measure under real load. Always bound the pool size and queue so traffic spikes don't exhaust memory.
</details>
    
