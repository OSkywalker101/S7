<!-- Slide number: 1 -->
Solutions To Common Parallel Programming Problems

<!-- Slide number: 2 -->
Too Many Threads
Having more threads does not always improve performance.
Excessive threads can degrade program performance.

Two major reasons:
Thread creation and termination overhead.
Competition for limited hardware resources.
Each thread may get very little useful work.

Why Too Many Threads Reduce Performance
When work is divided among too many threads, each thread gets a smaller portion of work.
Thread creation and termination consume processing time.
More threads compete for CPU resources.
The overhead may become greater than the actual work performed.
Overall program execution becomes slower.

<!-- Slide number: 3 -->
 Time Slicing and Round Robin Scheduling
When software threads exceed available hardware threads, the OS uses scheduling.
Each thread gets a small amount of CPU time called a time slice.

When the time slice expires:
The current thread is suspended.
Another thread gets CPU time.
The suspended thread waits for its next turn.
This process is called preemptive scheduling.

Overheads of Time Slicing
Three major overheads:
1. Register State Overhead
CPU register values must be saved when a thread is suspended.
Register values are restored when the thread resumes.
Usually, this overhead is relatively small.
2. Cache Overhead
Threads compete for limited cache memory.
One thread may replace another thread's frequently used data.
This causes more cache misses and slower execution.
3. Virtual Memory Overhead
Each thread requires memory for its stack and private data.
Too many threads compete for physical memory.
Excessive memory swapping can reduce performance.

<!-- Slide number: 4 -->
Cache Thrashing
Cache memory is much faster than main memory.
Cache has limited storage capacity.

When multiple threads compete for cache:
One thread's data may replace another thread's data.
Frequently used data may need to be loaded again.
Cache misses increase.
This condition is called cache thrashing.
It can reduced program performance.

Virtual Memory Thrashing
Virtual memory allows programs to use an address space larger than physical memory.
Frequently used data is kept in RAM.
Less frequently used data may be stored on disk.
Too many threads require additional memory for stacks and private data.
Memory pages may repeatedly move between RAM and disk.
This causes virtual memory thrashing.
In extreme cases, the program may run out of virtual memory.

<!-- Slide number: 5 -->
Thread Convoying
Thread convoying occurs when multiple threads wait for the same lock.

Consider the following situation:
Thread T1 acquires a lock.
T2, T3 and T4 wait for the lock.
T1's time slice expires before releasing the lock.
All waiting threads remain blocked until T1 resumes and releases the lock.
In fair locks, threads acquire locks in first-come-first-served order.
If one waiting thread is suspended, threads behind it may also be delayed.
Reduced parallel performance.

How to Avoid Too Many Threads
Limit the number of runnable threads.
Match the number of compute threads to available hardware threads.
Consider the number of processor cores and cache resources.
Avoid creating unnecessary threads.
Experiment with different thread counts to identify the best performance.
Never hard-code the number of threads; keep it as a tuning parameter.

<!-- Slide number: 6 -->
 A program can have many software threads and still perform efficiently if most threads are blocked.
| Runnable Threads | Blocked Threads |
| --- | --- |
| Ready to execute | Waiting for an event |
| Compete for CPU time | Do not use CPU time while blocked |
| Cause time-slicing overhead | Do not cause time-slicing overhead |
| Example: Matrix calculation | Example: Waiting for disk I/O |

<!-- Slide number: 7 -->
Separate Compute Threads and I/O Threads
Compute Threads
Perform calculations.
Runnable most of the time.
Should match available processor resources.
Obtain tasks from task queues.
I/O Threads
Handle input/output operations.
Spend most of their time waiting.
Examples: Disk operations, network requests and user input.
Usually do not contribute significantly to time-slicing overhead.

<!-- Slide number: 8 -->
Techniques for Efficient Thread Management
1. OpenMP
Programmer specifies loop iterations rather than manually managing threads.
OpenMP handles thread management.
Helps select an appropriate number of threads.
2. Thread Pool
Maintains a collection of long-lived threads.
Threads execute multiple tasks without being recreated each time.
Reduces thread creation and termination overhead.
Examples:
Java Executor
Windows ThreadPool
.NET ThreadPool
3. Work Stealing
Each thread maintains its own collection of tasks.
When a thread runs out of tasks, it takes tasks from another thread.
Improves load balancing.
Helps maintain good cache utilization.

<!-- Slide number: 9 -->
Work Stealing – How It Works
Each thread has a private task queue.
Threads execute tasks from their own queues.
An idle thread checks another thread's queue.
It steals a task when it has no work.
Large tasks are preferred for stealing.
Benefits:
Better load balancing.
Reduced idle time.
Improved cache utilization.

Note
More threads do not necessarily mean better performance.
Excessive threads cause:
Thread management overhead.
Cache thrashing.
Virtual memory thrashing.
Thread convoying.
Efficient thread management improves parallel performance.
Use OpenMP, thread pools and work-stealing techniques.
Select the optimal number of runnable threads through experimentation.

<!-- Slide number: 10 -->
Data Race:
Occurs when multiple threads access and modify shared data without proper synchronization.
Results may vary depending on thread execution order.
Example: Two threads updating the same variable x may produce unexpected results.
- Deadlock:
Occurs when two or more threads wait indefinitely for resources held by each other.
No thread can proceed.
Example: T1 holds Lock A and waits for Lock B, while T2 holds Lock B and waits for Lock A.
- Live Lock:
Occurs when threads continuously respond to each other's actions but make no progress.
Threads remain active but cannot complete their tasks.
Example: Two people repeatedly changing directions to avoid each other in a narrow corridor.

<!-- Slide number: 11 -->
Live Lock:
Livelock is a concurrency problem in which two or more threads continuously change their states in response to each other's actions without making any actual progress toward completing their tasks.
Unlike a deadlock where threads are completely blocked and idle threads in a livelock remain active and consume CPU cycles, yet the program stays stuck in an endless loop.
Real-World Analogy
Consider two people walking toward each other in a narrow corridor. Both politely step aside in the same direction to let the other pass, realize they are still blocking each other, and simultaneously step back to the other side repeating this indefinitely without either person moving forward.

<!-- Slide number: 12 -->
Parallel Programming Example
Livelock commonly occurs when threads use non-blocking "try-lock and release" (backoff) strategies to avoid deadlock:
Thread 1 acquires Lock A and tries to acquire Lock B (try_lock(B)).
Thread 2 simultaneously acquires Lock B and tries to acquire Lock A (try_lock(A)).
Seeing that the second lock is busy, both threads politely release the lock they already hold to prevent deadlock.
Both threads immediately retry at the exact same time, re-acquiring their first lock and failing on the second lock repeatedly—executing instructions continuously without ever entering their critical sections.
How to Prevent Livelock
Randomized Exponential Backoff: Introduce a random delay before retrying so competing threads do not retry in lockstep.
Fixed Lock Ordering: Enforce a strict global order (such as acquiring locks by memory address or alphabetical order) so circular contention never arises.

<!-- Slide number: 13 -->

![](Picture1.jpg)
Data Races Can Be Hidden in Program Statements
Data races are not always easy to identify in parallel programs.
Even simple statements such as x += 1 can cause race conditions.
The statement x += 1 internally involves:
Reading the value of x.
Adding 1 to the value.
Writing the updated value back to x.
Two threads may execute these steps simultaneously, causing incorrect results.
Different expressions or function calls may access the same shared variable.
Even a single instruction may be internally divided into multiple read and write operations by hardware.
Therefore, simple-looking statements do not guarantee safe access to shared data.

<!-- Slide number: 14 -->

![](Picture1.jpg)
Detecting and Preventing Data Races
- Intel Thread Checker:
Detects potential race conditions in parallel programs.
Identifies conflicts based on actual memory locations rather than variable names.
- Intentional Data Races:
Sometimes threads read a shared variable while another thread updates it.
Such access must be atomic to avoid reading or writing corrupted data.
- Atomic Operations:
Ensure that read and write operations happen as a single indivisible operation.
Non-atomic access may produce incorrect or incomplete data.
- Higher-Level Race Conditions:
Individual operations may be synchronized, but a combination of operations may still cause a race.
Example: Two threads simultaneously check whether a key exists in a list and both insert the same key.
Solution: Use a lock to protect the entire check-and-insert operation and ensure that duplicate keys are not inserted.

<!-- Slide number: 15 -->

![](Picture1.jpg)
Performance Overhead of Locks
Adding locks prevents race conditions but may reduce program performance.
Low-level components may use locks, but high-level components may also require locks.
This can result in unnecessary or duplicate locking.
Unnecessary locks introduce additional overhead.
If a lock is not being contested, its performance impact is usually small because lock implementations optimize this situation.
Best Practice:
Avoid unnecessary locks.
Use locks at the appropriate level.
Provide internal locking when components need to be independently thread-safe.

<!-- Slide number: 16 -->
Deadlock
Deadlock occurs when two or more threads wait indefinitely for locks held by each other.
It prevents threads from proceeding with their execution.
Example:
Thread 1 acquires Lock A and waits for Lock B.
Thread 2 acquires Lock B and waits for Lock A.
Both threads wait indefinitely because neither releases its lock.

Program execution gets stuck, and no further progress is made.

![](Picture2.jpg)

<!-- Slide number: 17 -->
Deadlock – Conditions and Prevention
Four Necessary Conditions for Deadlock:
Mutual Exclusion: Only one thread can access a resource at a time.
Hold and Wait: A thread holds one resource while waiting for another.
No Preemption: A thread does not release its acquired resource until it finishes using it.
Circular Wait: Threads form a cycle, where each thread waits for a resource held by another thread.
Methods to Prevent Deadlock:
Resource Replication: Create separate copies of resources for each thread to avoid sharing and locking.
Fixed Lock Ordering: Always acquire locks in the same order (e.g., Lock A before Lock B).
Alphabetical Ordering: Acquire locks based on their names in alphabetical order.
Structural Ordering: Acquire locks based on the order of elements in a linked list or tree.
Address-Based Ordering: Acquire locks according to their memory addresses.

Deadlock can be prevented by breaking at least one of the four necessary conditions.

<!-- Slide number: 18 -->

![](Picture1.jpg)
Advantages:
Prevents circular waiting.
Avoids deadlocks.
Ensures consistent lock acquisition.
Locks Ordered by Their Addresses
To prevent deadlock by ensuring that all threads acquire locks in the same order.

- assert(&x != &y);
Checks that both locks are different.
- if (&x < &y)
Compares the memory addresses of locks X and Y.
If X has a smaller address, acquire X first and then Y.
- else
If Y has a smaller address, acquire Y first and then X.

<!-- Slide number: 19 -->
Acquire Lock X: The thread first tries to acquire lock X.
Try Lock Y: It then attempts to acquire lock Y.
Check Lock Y:
If successful, both locks are acquired and the loop exits.
If unsuccessful, the thread releases lock X.
Wait: The thread waits for a random amount of time.
Retry: It tries to acquire both locks again.
Exponential Backoff: The waiting interval increases exponentially (1, 2, 4, 8, 16, ...).

![](Picture1.jpg)
Deadlock Prevention Using Try Lock and Exponential Backoff
- Avoid Holding Locks During External Calls:
Do not hold a lock while calling functions outside the component.
This helps prevent circular waiting and deadlocks.
- Try Lock Approach:
A thread attempts to acquire the required locks using a try-lock operation.
If it cannot acquire all the locks, it releases the locks it already holds.
It then tries again later.
- Exponential Backoff:
After releasing the locks, the thread waits for a random amount of time.
The waiting interval doubles after each unsuccessful attempt.
This reduces repeated conflicts between threads.
- Disadvantage:
Backoff schemes are not fair.
A particular thread is not guaranteed to make progress.
Lock ordering is preferred when fairness is important, whereas try lock with exponential backoff helps avoid deadlock when sorting locks is difficult.

<!-- Slide number: 20 -->
Heavily Contended Locks
A heavily contended lock occurs when many threads try to acquire the same lock simultaneously.
Only one thread can execute the critical section at a time.
Other threads must wait until the lock is released.
This creates a queue of waiting threads, called Thread Convoying.
It reduces program performance because threads spend more time waiting than executing.
The problem becomes worse with fair locks because if one waiting thread is suspended, other threads behind it must also wait.
Example – Tollgate Analogy:
Consider a tollgate on a busy highway.
If vehicles arrive faster than the tollgate can process them, a traffic jam occurs.
Similarly, when threads request a lock faster than it can be released, they form a queue.

Heavily contended locks increase waiting time and reduce parallel program performance.

<!-- Slide number: 21 -->
Meaning of Priority Inversion
Priority inversion occurs when a high-priority thread is blocked by a low-priority thread holding a lock.
Even though the high-priority thread should execute first, it cannot proceed until the low-priority thread releases the lock.
This can delay important tasks.
 Example of Priority Inversion
Consider three threads and one CPU:
Low-priority thread (L): Acquires a lock and enters the critical section.
High-priority thread (H): Tries to acquire the same lock but gets blocked because L holds it.
Medium-priority thread (M): Gets CPU time because it has higher priority than L.
Priority Inversion

![](Picture1.jpg)
L cannot execute and release the lock because M keeps using the CPU.
H continues waiting for L to release the lock.
A medium-priority thread indirectly delays a high-priority thread.

<!-- Slide number: 22 -->
Priority Inheritance
A technique used to prevent priority inversion.
When a high-priority thread waits for a lock held by a low-priority thread:
The low-priority thread temporarily inherits the high priority.
It gets an opportunity to execute and release the lock.
Its original priority is restored after releasing the lock.
This helps the high-priority thread proceed sooner.
Priority Ceiling
An alternative technique to priority inheritance.
A maximum priority, called the priority ceiling, is assigned to each mutex.
The ceiling is the highest priority of any thread expected to acquire that mutex.
When a thread acquires the mutex, its priority is raised to the ceiling value.
Its priority is restored after releasing the mutex.
Priority Inheritance vs Priority Ceiling

| Priority Inheritance | Priority Ceiling |
| --- | --- |
| Priority increases when necessary. | Priority increases immediately when the lock is acquired. |
| Reactive (lazy) approach. | Proactive (eager) approach. |
| Increases priority when a high-priority thread is blocked. | Uses the predefined ceiling priority of the mutex. |

<!-- Slide number: 23 -->
Support in Operating Systems
Windows Mutexes: Support priority inheritance by default.
POSIX Threads (Pthreads): Priority inheritance and priority ceiling are optional features.
Pthreads functions:
pthread_mutexattr_setprotocol() – Sets the mutex protocol.
pthread_mutexattr_getprotocol() – Retrieves the mutex protocol.

Priority Inversion in Custom Locks
Programmers implementing their own locks or busy waits may encounter priority inversion.
Spin locks are a common example.
If priority inheritance or priority ceiling cannot be implemented, it is better to restrict lock usage to threads having the same priority.

<!-- Slide number: 24 -->
Solutions to Common Parallel Programming Problems
Fine-Grained Locking
Fine-grained locking uses multiple locks instead of one common lock.
Each part of a shared data structure has its own lock.
This allows multiple threads to access different parts simultaneously.
It improves parallelism and reduces lock contention.
Example: Hash Table
A hash table contains an array of buckets.
Each bucket stores keys that map to the same array location.
Each bucket has its own lock.
Different threads can access different buckets at the same time.

![](Picture3.jpg)

<!-- Slide number: 25 -->
Challenges of Fine-Grained Locking
Fine-grained locking works well when the number of buckets is fixed.
If the hash table grows, the bucket array must be resized.
Resizing may require stopping other threads from accessing the array.
A reader-writer lock can solve this problem.
If buckets are very small, maintaining separate locks creates additional memory overhead.
Fine-grained locking improves concurrency but increases implementation complexity.
Reader-Writer Locks
A reader-writer lock is useful when a shared data structure is frequently read but rarely modified.
Working:
Multiple readers can access shared data simultaneously.
Only one writer can access the data at a time.
Readers cannot access data while a writer holds the lock.
Writers must wait until all readers release the lock.

![](Picture4.jpg)

<!-- Slide number: 26 -->
Hash Table Using Reader-Writer Locks
The hash table uses two types of locks.
1. Reader-Writer Mutex
Protects the array descriptor.
The array descriptor stores the array's size and memory location.
Allows multiple threads to read the array descriptor.
Allows only one thread to resize the array.
2. Bucket Mutex
Each bucket has its own normal mutex.
Protects individual bucket operations.
Working:
To access a bucket, a thread first acquires a reader lock on the array descriptor.
Then it acquires that bucket's mutex.
Different threads can access different buckets simultaneously.
To resize the array, a thread requests the writer lock.
The writer lock ensures that other threads cannot access the array descriptor during resizing.

<!-- Slide number: 27 -->
Advantages and Limitations of Reader-Writer Locks
Advantages
Multiple readers can execute simultaneously.
Reduces contention when read operations are frequent.
Useful when write operations are less frequent.
Supports safe resizing of shared data structures.
Limitations
Requires additional locking operations.
Every bucket access requires two locks in the described implementation.
High reader activity can cause memory contention.
Locking overhead may reduce performance when contention is low.

<!-- Slide number: 28 -->
Non-Blocking Algorithms
Non-blocking algorithms are algorithms designed to perform operations without using traditional locks.
Main Characteristics:
Threads do not wait for a lock to become available.
Stopping one thread does not prevent other threads from making progress.
They use atomic operations.
They help avoid lock-related problems.
Three Types of Non-Blocking Guarantees
| Type | Meaning |
| --- | --- |
| Obstruction Freedom | A thread progresses when there is no contention. |
| Lock Freedom | At least one thread makes progress. |
| Wait Freedom | Every thread makes progress within a finite number of its own steps. |

<!-- Slide number: 29 -->
Advantages and Challenges of Non-Blocking Algorithms
Advantages
Avoids lock contention.
Avoids priority inversion.
Avoids convoying.
One stopped thread does not block the entire system.
Challenges
Difficult to design and implement.
Must handle different possible instruction execution orders.
Requires careful use of atomic operations.
Difficult to debug and verify.
Example:
Instead of using a lock to increment a shared counter, use an atomic increment operation.

<!-- Slide number: 30 -->

![](Picture2.jpg)
Atomic Operations & Race Conditions (InterlockedDecrement)
Why the "WRONG" Code Fails (Race Condition):
Separating InterlockedDecrement from if (p->ref_count == 0) creates a gap between updating and reading shared state
Another thread can modify ref_count or delete p in between, causing use-after-free, double free, or wrong deletion
Why the "CORRECT" Code Works:
InterlockedDecrement atomically decrements the count and returns the new resulting value in one step
Only the exact thread that brings ref_count to 0 gets 0 back and runs delete p once

<!-- Slide number: 31 -->
Compare-and-Swap (CAS)
CAS stands for Compare-And-Swap.
It is an atomic operation used in non-blocking algorithms.
Working:
Read the current value of a shared variable.
Calculate the new value.
Compare the current value with the previously read value.
If both values match, update the variable.
Otherwise, retry the operation.
Example:
Suppose shared variable x = 10.
Thread reads x = 10.
It calculates new value x = 20.
CAS checks whether x is still 10.
If yes, it updates x to 20.
If another thread has modified x, the operation fails and retries.
CAS prevents an update based on an outdated value.

<!-- Slide number: 32 -->
Locked vs. Lockless Fetch-and-Op (InterlockedCompareExchange)
LockedFetchAndOp (Pessimistic / Lock-Based):
Acquires a lock before modifying x = op(x) and releases it afterward
Blocks other threads from entering the critical section—safe, but risks contention, blocking, or priority/lock overhead
NonBlockingFetchAndOp (Optimistic / CAS Loop):
Reads x_old = x, computes x_new = op(x_old) locally, then calls InterlockedCompareExchange(&x, x_new, x_old) (returns prior value of x as x_was)
If another thread changed x, x_was != x_old, so the loop retries with the fresh value; if equal, x updates atomically without locks

![](Picture2.jpg)
CAS loops avoid lock blocking and scale better under low-to-moderate contention, though heavy contention can cause retries

<!-- Slide number: 33 -->
ABA Problem
The ABA problem occurs when a thread reads a value A, another thread changes it from A to B and then back to A, and the first thread incorrectly assumes that nothing has changed.
Example:
Initially, a shared variable contains A.
Thread 1 reads A.
Thread 2 changes A to B.
Thread 2 changes B back to A.
Thread 1 performs CAS.
CAS finds A and succeeds.
Thread 1 does not realize that the value changed in between.

<!-- Slide number: 34 -->

![](Picture6.jpg)

![](Picture2.jpg)

![](Picture4.jpg)
Lockless Linked Stack & The ABA Problem (BrokenLocklessPush / BrokenLocklessPop)
Why It's Called "Broken" (The ABA Problem):
Top only compares pointer values (t_old), not whether the node at that address was popped, freed/reused, and pushed back
Thread 1 reads Top = A and t_new = A->next (say B), then pauses before InterlockedCompareExchange
Thread 2 pops A and B (and maybe frees/reuses A), then pushes A back onto Top—now Top is A again (A -> B or A -> C), so Thread 1's CAS succeeds on a stale t_new, corrupting or dropping stack nodes
How the CAS Loop Attempts Push & Pop:
BrokenLocklessPush links node->next = t_old and tries InterlockedCompareExchange(&Top, node, t_old) until uncontended
BrokenLocklessPop reads t_old = Top and t_new = t_old->next, then tries to swing Top from t_old to t_new

<!-- Slide number: 35 -->
Solutions to the ABA Problem
Common approaches include:
1. Avoid Reusing Nodes
Do not immediately reuse a node after removing it.
Allocate a fresh node instead.
Garbage collection can help manage memory safely.
2. Tagged Pointers
Associate a version number or serial number with the pointer.
Every update increments the version number.
Even if the pointer returns to its original value, the version number changes.
3. Hazard Pointers
Used to protect nodes that are currently being accessed by threads.
Prevent memory from being freed while another thread may still use it.

<!-- Slide number: 36 -->
Cache Line Ping-Ponging
Cache line ping-ponging occurs when multiple processor cores repeatedly modify the same cache line.
Multiple threads try to update shared data.
The cache line moves between processor cores.
Each core repeatedly requests ownership of the cache line.
This creates additional memory traffic.
Program performance decreases.
Solution:
Reduce contention on shared variables.
Distribute data across different cache lines where appropriate.
Choose between locking and non-blocking approaches based on performance testing.
Memory Reclamation Problem
Memory reclamation is the process of safely freeing memory that is no longer needed.
Problem in Non-Blocking Algorithms:
A thread removes a node from a shared linked list.
Another thread may still be accessing that node.
If the memory is freed immediately, the second thread may access invalid memory.
This can cause memory corruption or unexpected behaviour.
Solutions:
Use garbage collection.
Use hazard pointers.
Maintain a free list and delay freeing nodes until it is safe.

<!-- Slide number: 37 -->
Recommendations for Non-Blocking Algorithms
Atomic increment, decrement and fetch-and-add are generally safe for simple operations.
Fetch-and-op is useful for associative and commutative operations.
Designing lock-free linked lists and queues is complicated.
Use algorithms that have been properly tested and reviewed.
Understand memory reclamation before implementing non-blocking algorithms.
For ordinary applications, locks are often simpler and safer.
Non-blocking algorithms improve concurrency but require careful implementation.

<!-- Slide number: 38 -->

![](Picture4.jpg)
Thread-Safe Functions and Libraries
Thread Safety:
A function is thread-safe if multiple threads can execute it concurrently without causing incorrect results or corrupting shared data.
Important Points:
Functions should avoid modifying unprotected shared variables.
Shared data must be protected using locks or atomic operations.
Functions should clearly document their thread-safety guarantees.
Different objects can often be accessed concurrently if they do not share mutable state.
Example:
Two threads operate on two different string objects: generally safe.
Two threads modify the same shared reference count: synchronization is required
Client's View: Two separate string "penguin" objects—clients may assume each string is independent and safe to use concurrently
Physical Implementation: Both string_rep handles point to a single shared buffer holding "penguin" plus a reference_count (classic copy-on-write / shared-representation design)
Why Hidden Shared State Is Dangerous:
Even if caller code doesn't explicitly share a pointer or lock, mutating, copying, or destroying strings across threads touches hidden shared state (reference_count and character data).
Race conditions on reference_count or unsynchronized mutations/copies can cause data races, memory corruption, or crashes.

<!-- Slide number: 39 -->
Thread-Safe vs Thread-Unsafe Functions
Example: strtok()
strtok() is a C library function used to divide a string into tokens.
It maintains hidden internal parser state.
When multiple threads call it simultaneously, their operations may interfere.
Improved Approach:
Use strtok_r() in POSIX environments.
It maintains parser state separately for each caller.
Memory Issues in Multi-Core Programming
Modern processors can perform calculations much faster than data can be transferred from main memory.
Memory Bottleneck:
CPU speed has increased significantly.
Memory access speed has not increased at the same rate.
Processor cores may spend time waiting for data.
Multiple cores increase the demand for memory bandwidth.
Solution:
Reduce unnecessary memory access.
Store data efficiently.
Reuse data already available in cache.
Avoid unnecessary data movement between cores.

<!-- Slide number: 40 -->
Struct Member Ordering & Padding (struct Loose vs. struct Tight)
Why struct Loose Wastes Memory (Excess Padding):
Fields are ordered short s, int i, char c, Foo* p—forcing alignment gaps (shaded regions) before int i and Foo* p
On a 64-bit platform (8-byte pointer/alignment), scattered small types before larger types leave large unused holes
Why struct Tight Is More Compact:
Ordering fields by decreasing size/alignment (Foo* p, int i, short s, char c) packs members together cleanly with minimal trailing padding
Reduces memory footprint and improves cache density (more structs fit per cache line)
Improving Memory Bandwidth
Techniques to conserve memory bandwidth:
1. Pack Data Tightly
Store Boolean values using bits instead of one byte per value, where appropriate.
Use the smallest integer type that can hold the required values.
2. Reduce Structure Padding
Arrange structure fields in descending order of size.
This can reduce unused memory space.
3. Avoid Excessive Packing
Very tightly packed structures may cause misaligned memory access.
Misaligned access can reduce performance.

![](Picture4.jpg)

<!-- Slide number: 41 -->
Working in the Cache
Cache Memory:
Cache is a small, fast memory located close to the processor.
It stores frequently accessed data.
Accessing data from cache is faster than accessing main memory.
Techniques to improve cache usage:
Cache-oblivious blocking: divide a large problem into smaller subproblems.
Loop interchange: change the order of nested loops.
Data reuse: reuse data already loaded into cache.
Reduce cache footprint: minimize the amount of data accessed repeatedly.

<!-- Slide number: 42 -->
Sieve of Eratosthenes – Cache-Unfriendly Approach
Find all prime numbers up to a given number n.
Working:
Create an array to mark composite numbers.
Start from number 2.
If a number is not marked composite, consider it prime.
Mark all its multiples as composite.
Continue until the square root of n.
Count the remaining unmarked numbers.
Problem:
The inner loop repeatedly accesses a large array.
The array may be larger than the available cache.
This causes frequent memory accesses.
Performance decreases for large input values.

<!-- Slide number: 43 -->
How It Works:
Allocates a bool array composite of size n + 1 and zeros out the first n bytes (note: n + 1 bytes are allocated, though memset only clears n bytes).
For each prime i up to m = sqrt(n), Strike marks multiples (2*i, 3*i, ...) as true using a step size (stride) of i.
Counts remaining unmarked (!composite[i]) entries across [2..m] and [m+1..n], then frees composite.
Why It's Cache-Unfriendly:
Large stride values (i) cause Strike to jump across wide memory intervals on a potentially large composite array, leading to frequent cache misses when the working set exceeds CPU cache.
A cache-friendly version processes smaller blocks/segments at a time so multiples of primes are struck while data stays hot in cache

![](Picture2.jpg)

<!-- Slide number: 44 -->
Cache-Friendly Sieve of Eratosthenes
Improved Approach:
Divide the large array into smaller sections called windows.
Process one window at a time.
Keep the active window in cache as much as possible.
Store the positions of unfinished marking operations.
Continue processing the next window.
Advantages:
Reduces unnecessary memory access.
Improves cache utilization.
Reduces memory bottlenecks.
Performs better for large input values.

<!-- Slide number: 45 -->
This code optimizes the Sieve of Eratosthenes for CPU cache locality by breaking the upper range (m+1 to n) into small windows of size roughly m = sqrt(n) instead of walking the full array repeatedly for each prime.
How It Works:
Finds primes i up to m = sqrt(n), strikes their multiples inside [2..m], and stores each prime factor in factor[] along with the next multiple to strike in striker[]
Loops over composite in windows of size ~m ([window..limit]), applying all stored factor[] strides within that small window so the slice stays hot in cache
Counts unmarked primes in each window, frees allocated arrays, and returns count
Why It's Cache-Friendly:
Each window is small enough (~sqrt(n) booleans) to fit much better in CPU cache, reducing cache misses compared to striding across a large array for every prime.

![](Picture2.jpg)

<!-- Slide number: 46 -->
Cache-Friendly vs Cache-Unfriendly Sieve
| Cache-Unfriendly | Cache-Friendly |
| --- | --- |
| Processes a large array directly | Processes smaller windows |
| More cache misses for large inputs | Better cache utilization |
| More main memory access | Reduces memory traffic |
| Simpler implementation | More complex implementation |
| Slower for sufficiently large inputs | Can be significantly faster |

![](Picture5.jpg)

<!-- Slide number: 47 -->
Memory Contention
Memory contention occurs when multiple processor cores access or modify shared data, resulting in additional memory traffic and reduced performance.
In multicore processors, data moves between cores as well as between cores and main memory.
These transfers happen automatically due to read and write operations.
Sharing data between cores can increase memory traffic.
Reducing shared data helps improve performance.
Two types of data dependencies:
1. Read-Write Dependency
One core writes to a cache line.
Another core reads the same cache line.
2. Write-Write Dependency
One core writes to a cache line.
Another core also writes to the same cache line.

<!-- Slide number: 48 -->
How to Minimize Memory Contention
Techniques:
Minimize shared memory locations.
Allow each thread to work on its own local copy of data.
Avoid frequent updates to common variables.
Merge individual results after all threads complete execution.
Example:
Suppose four threads calculate the sum of numbers.
Traditional approach – Shared variable
Thread 1
Thread 2
Thread 3
Thread 4
Common shared sum variable
All threads update the same variable
Improved approach – Private variables
T1
Local sum
T2
Local sum
T3
Local sum
T4
Local sum
Combine partial sums
Final sum calculated after all threads finish
Advantage: Reduces memory contention and improves parallel performance.

<!-- Slide number: 49 -->
Multithreaded Sieve of Eratosthenes
The Sieve of Eratosthenes is used to find prime numbers up to a given number n.
Parallel implementation:
First, fill the factor array sequentially.
Divide the composite array into smaller windows.
Assign different windows to different threads.
Each thread processes its own window.
Combine the partial prime counts at the end.

<!-- Slide number: 50 -->

![](Picture4.jpg)

![](Picture2.jpg)
This code parallelizes the windowed Sieve of Eratosthenes using OpenMP so multiple threads process different number windows independently and sum prime counts safely.
How It Works:
Thread-local buffers: Inside #pragma omp parallel, each thread allocates its own small composite and striker arrays (~sqrt(n)), avoiding false sharing and heavy memory allocations across windows.
Base prime setup: #pragma omp single finds primes up to m = sqrt(n), strikes their multiples in [2..m], counts them, and records the prime factors in factor[].
Parallel window processing: #pragma omp for reduction(+:count) distributes windows of size ~m across threads; each thread resets its local composite buffer, computes striker[] offsets relative to base/window when non-contiguous, marks multiples via Strike, counts unmarked primes locally, and safely reduces (+) into count.
Cleanup: Frees per-thread striker and composite arrays at the end of the parallel region, frees factor, and returns count.

<!-- Slide number: 51 -->
Cache-related Issues in Parallel Programming
Processor performance depends on fetching data from cache rather than main memory.
Modern caches generally work efficiently for sequential programs.
Parallel programming introduces additional cache-related challenges.
Multiple processors may access shared memory simultaneously.
Cache communication overhead can reduce parallel performance.
False Sharing

![](Picture8.jpg)
False sharing occurs when multiple threads modify different variables located in the same cache line.
The variables are logically independent but share the same cache line.
When one processor writes to the cache line, another processor's copy may become invalid.
The cache line must move between processor caches.
This repeated movement is called cache line ping-ponging.
Example:
Thread 1 increments variable x.
Thread 2 increments variable y.
Both variables are stored in the same cache line.
The cache line repeatedly moves between the two cores, reducing performance.

<!-- Slide number: 52 -->
Performance Impact and Cache Line Alignment
False sharing can significantly reduce the performance of parallel programs.
Performance improves when variables accessed by different threads are placed in separate cache lines.
In the example from the textbook:
Each array element is a 4-byte integer.
A stride of 16 separates elements by 16 x4 = 64 bytes.
The cache sector size is 64 bytes.
Each thread accesses a separate cache sector.
Performance improved by nearly 100 times compared with all threads sharing the same cache line.
Solution: Cache Line Alignment
Align variables or objects on cache line boundaries.
Use compiler alignment directives where supported.
Allocate memory with suitable padding to separate frequently modified variables

<!-- Slide number: 53 -->

![](Picture2.jpg)

![](Picture4.jpg)

<!-- Slide number: 54 -->
Techniques to Avoid False Sharing
1. Cache Line Padding
Add padding between variables accessed by different threads.
Ensure each thread's frequently modified data occupies a separate cache line.
2. Cache Line Alignment
Align memory blocks on cache line boundaries.
Use aligned memory allocation techniques.
3. Thread-private Data
Give each thread its own private copy of data.
Avoid frequent updates to shared memory.
4. Merge Results
Allow threads to work independently.
Combine their results after parallel execution.

<!-- Slide number: 55 -->
Memory Consistency
Memory consistency defines how memory operations performed by one hardware thread are observed by other threads.
In sequential programs, memory has a well-defined state at any instant.
This property is called Sequential Consistency.
In parallel programs, different threads may observe memory operations in different orders.
This occurs because data passes through buffers and caches before reaching main memory.
Sequential Consistency vs. Relaxed Consistency
Sequential Consistency
Memory operations appear in the order in which they are issued.
All threads observe a consistent ordering of memory operations.
Relaxed Consistency
Memory operations may be reordered.
A later write may reach memory before an earlier write.
A faster read may pass a slower read.
Reads and writes may also pass each other.

<!-- Slide number: 56 -->
Hardware Memory Reordering
When a processor writes data, it passes through buffers and caches before reaching main memory.
A later write may reach main memory earlier than an earlier write.
A read requiring main-memory access may take longer than a read served from cache.
The processor may allow the faster read to complete first.
A processor must preserve the order of its own operations as required for correct execution, but other processors may observe them differently.
Example:
Thread 1:
Write X = 1
Write Y = 1
Thread 2 may observe the update to Y before the update to X under relaxed consistency.
Compiler Reordering and Its Effects
Compilers may reorder instructions to improve program performance.
Compiler reordering is important for optimization.
Example: Loop-invariant reads may be moved outside a loop to avoid repeated memory access.
Older languages such as Fortran, C, and C++ evolved when parallel processors were uncommon.
Compilers may assume that code executes in a single-threaded environment.
Compiler reordering can affect programs even when threads are time-sliced on a single hardware thread.
Role of volatile
The textbook highlights the use of the volatile keyword in certain language and architecture memory-ordering situations.
Programmers must consider both hardware and compiler reordering when writing parallel programs.

<!-- Slide number: 57 -->
Current IA-32 Architecture
IA-32 approximately follows sequential consistency.
It maintains compatibility with legacy software.
Strict sequential consistency may reduce processor performance.
IA-32 balances performance and correctness using a slightly relaxed memory model.
This memory model is called Processor Order.
Two important rules:
1. Relaxation for performance: A thread sees other threads’ reads and writes in the original order, except that a read may pass a write to a different location. This reordering rule allows a thread to read from its own cache even if the read follows a write to main memory. This rule does not cover “nontemporal” writes.
2.Strictness for correctness: An instruction with the LOCK prefix acts as a memory fence. No read or write may cross the fence. This rule stops relaxations from breaking typical synchronization idioms based on the LOCK instructions. Furthermore, the instruction xchg has an implicit LOCK prefix in order to preserve old code written before the LOCK prefix was introduced.

<!-- Slide number: 58 -->
Memory Fences and Dekker’s Algorithm
Dekker’s Algorithm
Dekker’s Algorithm is a software-based mutual exclusion algorithm.
Two threads use variables X and Y, initially set to zero.
Each thread writes to one variable and reads the other.
Under sequential consistency, both threads cannot read zero simultaneously.
Under relaxed consistency, both threads may read zero because reads can pass writes.
Solution: Insert explicit memory fence instructions to prevent incorrect reordering.

<!-- Slide number: 59 -->
Figure 7.23(a) demonstrates the key sequence in
Dekker’s Algorithm.
Two variables X and Y are initially zero.
Thread 1 writes X and reads Y.
Thread 2 writes Y and reads X.
On a sequentially consistent machine, no matter how the reads and writes are interleaved, no more than one of the threads reads a zero.
The thread reading the zero is the one allowed into the exclusion region.
On IA-32, and just about every other modern processor, both threads might read 0, because the reads might pass the writes.
The code behaves as if written in Figure 7.23(b)

![](Picture2.jpg)
Figure 7.23(c) shows how make the sequence work by inserting explicit memory fence instructions. The fences keep the reads from passing the writes.
Table 7.1 summarizes the three types of IA-32 fence instructions.

![](Picture8.jpg)

<!-- Slide number: 60 -->
Nontemporal Stores and Write Combining in IA-32
Nontemporal Stores: Allow write operations to be observed by other processors in a different order than they were issued.
Purpose: Improve bus efficiency by combining multiple write operations.
Examples: IA-32 string operations such as MOVS and STOS can be nontemporal.
SFENCE: The producer should execute an SFENCE before signaling the consumer that data is ready.
Write Combining: Temporarily stores write operations in a buffer and commits them to cache or main memory in a different order.
Memory Ordering: Most IA-32 systems use processor order to maintain compatibility with legacy software.

<!-- Slide number: 61 -->
Itanium Architecture – Memory Consistency
Itanium uses a relaxed memory model, allowing memory operations to be reordered for better performance.
Programmers must use proper synchronization to avoid race conditions.
In message passing, Thread 1 writes data and then sets a flag (IsReady).
Thread 2 waits for the flag and then reads the data.
Reordering may cause Thread 2 to read the data before Thread 1 finishes writing it.
Declaring IsReady as volatile helps maintain the required ordering.

![](Picture8.jpg)

<!-- Slide number: 62 -->
Acquire and Release – Two Common Idioms
1. Message Passing Idiom
Sender writes the message and then performs a release operation.
Receiver performs an acquire operation before reading the message.
This ensures the receiver reads the data after it has been written.
A volatile flag or suitable atomic operation can provide acquire/release behavior.
2. Memory Cage Idiom
A memory cage begins with an acquire fence and ends with a release fence.
These fences prevent memory operations inside the cage from moving outside it.
However, separate cages may overlap due to instruction reordering.

![](Picture4.jpg)

<!-- Slide number: 63 -->
Double-Check Idiom and Memory Fences
Double-checking is commonly used for lazy initialization in multithreaded programs.
It checks whether a data structure is initialized before accessing or initializing it.
In the Itanium architecture, declaring the flag as volatile provides the required acquire/release behavior.
The acquire fence between the outer if condition and reading the data structure is important.
Without this fence, the compiler or processor may move a read before the condition.
A full memory fence, such as __memory_barrier(), is required in certain cases, including fixing Dekker’s algorithm.

![](Picture6.jpg)

<!-- Slide number: 64 -->
Memory Consistency in High-Level Languages
Use the programming language's built-in synchronization primitives to handle memory consistency.
These primitives normally include the required memory fences.
Memory consistency problems mainly arise when programmers create their own synchronization mechanisms.
If custom synchronization is necessary, the rules depend on the programming language and hardware architecture.
Guidelines for Different Languages
| Language | Guidelines |
| --- | --- |
| C and C++ | No portable solution at present. For Windows IA-32 compilers, use inline assembly to insert fence instructions. For Itanium, follow message-passing and memory-cage idioms with appropriate volatile variables. |
| .NET | Use volatile declarations, following the Itanium approach. |
| Java | Following the JSR-133 memory model revision, use volatile declarations, similar to Itanium and .NET. |

<!-- Slide number: 65 -->
Avoiding Pipeline Stalls on IA-32
First focus on correct parallel decomposition.
Next, optimize cache usage and avoid false sharing.
Consider pipeline optimization only as the final performance-tuning step.
Pentium 4 and Pentium D processors use deep pipelines and out-of-order execution.
Serializing instructions force previous instructions to complete before subsequent instructions execute.
Examples: LOCK prefix, memory fences, CPUID, and memory-based XCHG.
Minimize unnecessary use of these instructions because they can reduce performance.
Spin-Wait Optimization Using PAUSE
In Hyper-Threading (HT) processors, a spinning thread may consume hardware resources.
It may even starve the thread it is waiting for.
PAUSE instruction: Used on Pentium 4 and later IA-32 processors during spin-waiting.
HINT 0: Similar instruction on Itanium processors.
These instructions inform the processor that the thread is waiting, allowing resources to be used by other threads.
Exponential backoff can also reduce bus bandwidth consumption during spinning.
while (!IsReady)
    _asm pause;

R2 = Message;

<!-- Slide number: 66 -->
Data Organization for High Performance
| Locality | Meaning | Example |
| --- | --- | --- |
| Thread Private | Used by only one thread | Local thread data |
| Thread Shared Read Only | Shared but never modified | Lookup tables |
| Exclusive Access | Read/write access protected by a lock | Shared counter |
| Wild West | Read/write access by unsynchronized threads | Unprotected shared data |
A location's locality can change during program execution.
Good decomposition favors thread-private and shared read-only data.
These reduce bus traffic and synchronization requirements.
Avoid placing different locality types on the same cache line because this can cause false sharing.
Wild West data may be placed on separate cache lines to reduce interference.