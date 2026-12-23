# Multicore Architecture and Programming (23CY71/23CI71)
## Internal Assessment I & II - Answers

**Programme:** B.E. - CSE(AI&ML) and CSE(Cyber Security)  
**Term:** 24/08/26 - 17/12/26  
**IA-I Date/Time:** 14/10/26, 9:30AM-10:30AM | **Portions:** L1-L20 | **Max Marks:** 30 (answer any two full questions)  
**IA-II Date/Time:** 09/12/26, 9:30AM-10:30AM | **Portions:** L22-L42 | **Max Marks:** 30 (answer any two full questions)

---

## Internal Assessment - I

### 1a) Describe the role of parallel computing platforms in modern computing. (7 marks, L2, CO1)

**Why parallel platforms are needed**
- CPU clock scaling hit the power/heat wall (`P proportional to f * V^2`), deeper pipelining/ILP gave diminishing returns, and memory latency lagged CPU speed (the "memory wall").
- The industry moved from one fast core to multiple cores/processors. Extra cores give benefit only when software runs in parallel.

**What a parallel computing platform is**
- A combination of hardware + OS/runtime that executes multiple tasks/threads simultaneously (multiple cores/processors/nodes) and provides mechanisms for communication, synchronization, and memory access.

**Roles/types in modern computing**

| Platform | Role in modern computing |
|---|---|
| **Multi-core (single chip, shared memory)** | Common in laptops/phones/servers; threads share address space for low-latency communication in desktop, mobile, and real-time apps. |
| **SMP/UMA multiprocessor** | 2+ identical processors share one memory/bus; simple programming model for general servers (limited by bus/bandwidth contention). |
| **Distributed-memory clusters/multicomputers** | Each node has private memory; nodes communicate by message passing (MPI). Used for scalable HPC, big data, and cloud workloads. |
| **NUMA / hybrid shared-distributed** | Each node has local memory but one global address space; scales better than SMP; common in modern servers. |
| **SIMD/GPU & accelerators** | Many data-parallel units apply the same operation over large data sets (graphics, AI/ML, image/video processing). |
| **Hyper-Threaded/multithreaded cores** | Expose multiple hardware threads per core to hide stalls and improve utilization. |

**Impact/benefits**
- Higher throughput and performance, better responsiveness, efficient resource utilization, and better performance-per-watt.
- Enables scientific simulation, databases, web serving, multimedia, and AI workloads.
- Trade-off: requires parallel software, synchronization, and load balancing; Amdahl's law limits speedup.

---

### 1b) Analyse the performance of the error diffusion algorithm with a suitable example. (8 marks, L3, CO2)

**Problem**
- Convert a grayscale image `G(i,j)` (0-255) to a binary image `B(i,j)` (0/255) while preserving perceived quality by spreading quantization error to neighbouring pixels.

**Algorithm (Floyd-Steinberg error diffusion)**
For each pixel in raster order:
1. `old = img[i][j]`; `new = (old < 128) ? 0 : 255`; `img[i][j] = new`
2. `err = old - new`
3. Diffuse error to neighbours (with boundary checks):
   - right `(i, j+1)` += `err * 7/16`
   - bottom-left `(i+1, j-1)` += `err * 3/16`
   - bottom `(i+1, j)` += `err * 5/16`
   - bottom-right `(i+1, j+1)` += `err * 1/16`

**Example (3x3 block)**

Input:
```text
[120  200  150]
[ 30  240   80]
[160  100  220]
```
- Pixel (0,0): old = 120, new = 0, err = 120.
  - (0,1)=200 + 52.5 = 252.5
  - (1,0)=30 + 37.5 = 67.5
  - (1,1)=240 + 7.5 = 247.5
- Pixel (0,1): old = 252.5, new = 255, err = -2.5.
  - Propagates small negative error to (0,2), (1,0), (1,1), (1,2), etc.

Result: a binary image whose local density approximates original gray levels (better visual quality than plain thresholding).

**Performance/complexity analysis**
- Constant work per pixel (compare, subtract, 4 multiply-adds) => **time O(W*H)** for a `W x H` image.
- **Memory:** O(W*H) for image (in-place possible) and O(1) extra.
- **Memory access pattern:** sequential raster scan gives good spatial locality; compute intensity is low, so performance can be memory-bandwidth limited.
- **Main serial bottleneck:** loop-carried flow (RAW) dependence. Pixels `(i,j+1)`, `(i+1,j-1)`, `(i+1,j)`, `(i+1,j+1)` depend on error produced at `(i,j)`. Naive parallel execution in raster order is not safe.

**Parallel performance options and trade-offs**

| Approach | Performance | Trade-off |
|---|---|---|
| **Row/stripe decomposition + halo exchange** | Moderate speedup | Boundary rows need neighbour error; synchronization/communication overhead. |
| **Wavefront/anti-diagonal** | Good for dependence-limited problems | Pixels on same anti-diagonal are independent, but needs a barrier per diagonal; parallelism grows/shrinks. |
| **Independent tiles/block error diffusion** | High parallelism | Breaks error propagation at tile borders; quality loss/approximation. |
| **Pipeline by rows/stages** | Limited overlap | Constrained by dependence latency and pipeline fill/drain. |

**Assessment**
- Sequential algorithm is efficient (`O(N)` pixels) and cache-friendly but inherently serial due to error dependence.
- Achievable speedup is limited by the serial fraction + synchronization/communication overhead (Amdahl's law). Best practical gains come from wavefront or tiled approximation, with a quality-performance trade-off.

---

### 2a) Explain the process of hyper threading technology with a suitable example. (7 marks, L2, CO1)

**Definition**
- Hyper-Threading (HT/SMT, Intel) allows one physical core to present **two logical processors** to the OS, so two software threads can be scheduled on the same core.

**Process / how it works**
1. **Replicated per logical thread:** architectural registers, program counter, instruction pointers, interrupt/architectural state, register alias tables (each logical thread has its own context).
2. **Shared per physical core:** ALUs/FPU, caches (L1/L2), execution pipelines, branch predictors, buses.
3. **Fetch/issue:** the core fetches/decodes from both logical threads and dynamically issues ready micro-ops to idle execution units.
4. **Stall hiding:** when Thread A stalls (cache miss, branch mispredict, data dependency, pipeline bubble), Thread B uses free execution units.
5. **OS view:** OS sees 2 logical CPUs per core and schedules two threads; switching between logical threads is hardware-assisted.

**Example**
- 1 physical core with HT = 2 logical CPUs.
- Thread A executes `C[i] = A[i] + B[i]` but stalls on a memory load of `A[i]`.
- During the stall, Thread B executes integer instructions for another task.
- Without HT, execution units would idle during A's miss; with HT, core utilization improves.

**Performance note**
- HT is not equal to two full cores because execution resources are shared.
- Typical gain is workload-dependent (often around 10-30%); best when threads use different units.
- Contention for cache/bandwidth can reduce gains.

**Comparison**
- Single-core without HT: only software time-slicing (concurrency, not true parallel execution).
- HT: limited parallel issue within one core.
- Multi-core: true parallel execution across cores.

---

### 2b) Describe the different forms of decomposition with an example. (8 marks, L1, CO2)

Decomposition divides a problem into parts that can execute concurrently.

| Form | How it splits | Best when | Example |
|---|---|---|---|
| **Task (functional/control) decomposition** | Different functions/operations run in parallel | Independent tasks | Web server: one thread accepts connections, another reads request, another processes, another logs. |
| **Data (domain) decomposition** | Same operation on different chunks of data | Large arrays/images/matrices | Sum array of N elements: 4 threads each sum N/4 elements, then combine partial sums. |
| **Data-flow decomposition** | Split by data dependencies; a stage runs when input is ready | Producer-consumer dependencies | Image pipeline: read frame -> filter -> compress -> write; stages overlap on successive frames. |
| **Pipeline decomposition** | Ordered stages process a stream of items | Stream of similar items | Assembly/instruction-like pipeline: item 2 is in stage 2 while item 3 is in stage 1. |
| **Recursive decomposition** | Divide into subproblems of same form | Divide-and-conquer | Parallel merge sort/quicksort: sort left/right halves in parallel. |
| **Exploratory/speculative decomposition** | Explore multiple paths/options in parallel | Search/optimization | Parallel game-tree search; discard wrong paths. |
| **Geometric/domain (peer) decomposition** | Split spatial domain into neighbouring regions | Simulations/grids | Heat/CFD grid: each thread updates its block and exchanges halo/boundary values. |

**Example (data decomposition, array sum)**
- `A[1000]`, 4 threads: T0 sums 0-249, T1 250-499, T2 500-749, T3 750-999; master adds 4 partial sums.
- Dependency is minimal (only final reduction), so load can be balanced well.

**Key consideration**
- Choose a decomposition that maximizes independent work, balances load, and minimizes communication/synchronization.

---

### 3a) Apply Amdahl's Law to calculate the speedup and assess the performance of a parallel system for a given workload and number of processors. (5 marks, L4, CO1)

**Amdahl's Law**
- `Speedup(N) = 1 / ((1 - F) + F/N) = 1 / (S + (1-S)/N)`
- `F` (or `1-S`) = parallel fraction, `S` = serial fraction, `N` = number of processors.

**Assumed workload (for calculation)**
- Total time on 1 processor = 100 s.
- 80% parallelizable, 20% serial (`F=0.8`, `S=0.2`).

**Calculations**

| N | Speedup calculation | Speedup | Efficiency = Speedup/N |
|---:|---|---:|---:|
| 2 | `1 / (0.2 + 0.8/2) = 1/0.6` | 1.67x | 83.3% |
| 4 | `1 / (0.2 + 0.8/4) = 1/0.4` | 2.50x | 62.5% |
| 8 | `1 / (0.2 + 0.8/8) = 1/0.3` | 3.33x | 41.7% |
| ∞ | `1/S = 1/0.2` | 5.00x (max) | -> 0% |

**Assessment**
- Adding processors gives diminishing returns.
- Even infinite processors cannot exceed 5x because the 20% serial part dominates.
- To improve performance, reduce the serial fraction (optimize/parallelize serial code), not just add cores.
- With overhead `H(N)`, real speedup is lower: `Speedup = 1/(S + (1-S)/N + H(N))`.

---

### 3b) Compare runtime virtualization and system virtualization in terms of their features and applications. (5 marks, L2, CO2)

| Aspect | Runtime virtualization | System virtualization |
|---|---|---|
| **What is virtualized** | Language/runtime execution environment (bytecode/VM) | Whole hardware machine (CPU, memory, devices) |
| **Runs on** | Host OS + runtime engine | Hypervisor (Type 1 bare-metal or Type 2 hosted) on hardware/host OS |
| **Guest unit** | Managed application/bytecode (same OS) | Full guest OS + its applications |
| **Examples** | JVM (Java bytecode), .NET CLR/CIL | VMware/ESXi, Hyper-V, VirtualBox, KVM |
| **Isolation** | Process/sandbox level within OS | Strong OS-level isolation between VMs |
| **Overhead** | Runtime overhead (JIT, GC), lighter than full VM | Higher (virtual hardware, guest OS, extra scheduling layer) |
| **Portability** | High: "write once, run anywhere" where runtime exists | High across hardware; can run different OSes |
| **Threading** | Runtime maps managed threads to OS threads | Guest OS threads scheduled by guest OS, then by hypervisor onto hardware threads |
| **Control** | Less direct hardware control; GC/safety | Near-complete machine control; can run unmodified OS (full) or modified OS (paravirtualization) |
| **Applications** | Cross-platform apps, safe managed execution, web/enterprise apps | Server consolidation, isolation, testing multiple OSes, cloud IaaS, legacy OS support |

---

### 3c) Discuss the different types of messages in threading and parallel programming constructs. (5 marks, L2, CO3)

In message-based constructs, threads/processes communicate by **sending and receiving messages** instead of (or in addition to) sharing mutable memory, which reduces shared-state races.

**1. By synchronization behavior**
- **Synchronous (blocking) message:** sender blocks until receiver receives/acknowledges (and/or receiver blocks until message arrives). Gives tight coordination; can cause waiting/deadlock if misused.
- **Asynchronous (non-blocking) message:** sender posts message to a queue and continues; receiver fetches later. Improves overlap/throughput; needs buffering.

**2. By communication pattern/addressing**
- **Point-to-point (one-to-one):** one sender to one specific receiver/thread (e.g., task message to a worker).
- **Collective/broadcast (one-to-many/many-to-one):** broadcast to all, or gather/reduce results to one (common in MPI/message-passing models).

**3. By content/purpose**
- **Data messages:** carry payload/work items (e.g., matrix block, image tile, request object).
- **Control/signal messages:** carry commands/events such as start, stop, cancel, completion, error, or wake-up.

**4. By implementation context**
- **Shared-memory message queues:** producer enqueues, consumer dequeues; queue operations still need mutex + condition variable/semaphore internally.
- **OS/window/event messages:** posted/sent to a thread's message queue (Win32-style event-driven messaging).
- **Distributed message passing:** MPI send/receive across processes/nodes with explicit buffers.

**Example (producer-consumer)**
- Producer sends a data message (job) to a queue.
- Consumer blocks when queue is empty and processes messages when available.
- A "STOP" control message tells workers to exit.

---

## Internal Assessment - II

### 1a) What is the purpose of the `pthread_create()` function? Give syntax for the function. (3 marks, L2, CO3)

**Purpose**
- `pthread_create()` creates a new thread within the calling process.
- The new thread starts executing the specified start routine (function) with an optional argument.
- It runs concurrently with the caller and shares the process's code/data/OS resources, but has its own stack, registers, and program counter.

**Syntax**
```c
#include <pthread.h>

int pthread_create(pthread_t *thread,
                   const pthread_attr_t *attr,
                   void *(*start_routine)(void *),
                   void *arg);
```

**Parameters / return**
- `thread`: output thread ID.
- `attr`: thread attributes (NULL for default; stack size, detached state, scheduling policy/priority etc.).
- `start_routine`: function executed by the new thread.
- `arg`: single argument passed to the start routine (use struct pointer for multiple values).
- Return: `0` on success, non-zero error code on failure.
- Usually paired with `pthread_join()` (wait) or `pthread_detach()` (auto-reclaim).

---

### 1b) With an example, explain techniques for avoiding pipeline stalls on IA-32 architecture. (6 marks, L3, CO4)

Pipeline stalls waste CPU cycles. On IA-32, optimize in order: (1) decomposition, (2) cache/false sharing, (3) pipeline.

**Techniques**

1. **Minimize serializing instructions**
   - Serializing instructions force all prior instructions to complete before later ones start.
   - Costly examples: `LOCK`-prefixed instructions, `MFENCE/LFENCE/SFENCE`, `CPUID`, memory `XCHG` (implicit lock).
   - Use only when required for correctness; keep atomic/fenced sections small.

2. **Use memory fences only where needed (IA-32 ordering)**
   - IA-32 can allow a load to pass an earlier store to a different address (can break Dekker's algorithm).
   - Fences:
     - `mfence`: no reads/writes cross.
     - `lfence`: loads do not cross.
     - `sfence`: stores do not cross (useful before publishing data written by nontemporal stores).

3. **Avoid false sharing / cache-line ping-pong**
   - Different threads writing different variables on the same cache line cause invalidations and stalls.
   - Align/pad per-thread data to 64-byte cache lines.

4. **Handle spin-wait stalls (especially with Hyper-Threading)**
   - A spinning thread can starve its sibling logical thread and consume bus bandwidth.
   - Use `PAUSE` in spin loops (Pentium 4+), spin on read first, then attempt atomic `XCHG`/CAS, and apply exponential back-off.

5. **Reduce branch/data-dependency stalls**
   - Keep hot loops simple, avoid unpredictable branches, and use straightforward data flow.

**Example: busy-wait with PAUSE + exponential back-off**
```c
#include <stdint.h>

volatile long lock = 0;

static inline long atomic_xchg(volatile long *p, long val) {
    __asm__ __volatile__("xchg %0, %1" : "+r"(val), "+m"(*p) :: "memory");
    return val; /* old value */
}

void acquire(volatile long *p) {
    int delay = 1;
    while (1) {
        if (*p == 0) {                 /* read first: avoid bus-lock traffic */
            if (atomic_xchg(p, 1) == 0)
                return;                /* acquired */
        }
        for (int i = 0; i < delay; i++)
            __asm__ __volatile__("pause");
        if (delay < 1024) delay *= 2;  /* exponential back-off */
    }
}

void release(volatile long *p) {
    __asm__ __volatile__("" ::: "memory"); /* compiler barrier */
    *p = 0;
}
```
This avoids continuous locked bus cycles, reduces HT sibling starvation, and limits pipeline/memory-ordering stalls.

---

### 1c) Analyze the importance of `shared`, `private` and `firstprivate` clauses with examples. (6 marks, L4, CO5)

In OpenMP, data-scope clauses control visibility, correctness, and performance (race avoidance, memory traffic, copying overhead).

| Clause | Meaning | Why important | Example |
|---|---|---|---|
| `shared(x)` | One copy of `x` is visible to all threads. | Avoids unnecessary copies of large data; use for read-only data or intentionally shared state (with synchronization). | `#pragma omp parallel for shared(A,n)` reads same array `A`. |
| `private(x)` | Each thread gets its own uninitialized copy; original is not used inside region. | Prevents data races on temporaries/loop-local variables. | `int tmp; #pragma omp parallel for private(tmp)` gives each thread its own `tmp`. |
| `firstprivate(x)` | Each thread gets a private copy initialized from the master's value before the region. | Needed when threads must read an input value but must not modify the original/shared variable. | `int k=5; #pragma omp parallel firstprivate(k){ ... }` keeps original `k` as 5. |

**Example (correct scoping)**
```c
#include <omp.h>
#include <stdio.h>

int main() {
    int a[8] = {1,2,3,4,5,6,7,8};
    int n = 8;
    int sum = 0;
    int offset = 10;

    #pragma omp parallel for shared(a,n) firstprivate(offset) reduction(+:sum)
    for (int i = 0; i < n; i++) {
        int tmp = a[i] + offset;   /* tmp is private to each iteration/thread */
        sum += tmp;
    }

    printf("sum = %d\n", sum);    /* 36 + 80 = 116 */
    return 0;
}
```

**Analysis**
- `private` removes false dependencies/races on temporaries.
- `shared` avoids copying large structures and enables collaboration on common data.
- `firstprivate` preserves required initial values.
- Wrong scope can cause wrong results (race) or extra overhead.
- `default(none)` is recommended so every variable's scope is chosen explicitly.

---

### 2a) With a suitable example, explain how thread pools can be used to execute multiple tasks efficiently, and illustrate their advantages. (4 marks, L3, CO3)

**Concept**
- A thread pool is a set of long-lived worker threads created once.
- Tasks are submitted to a queue; idle workers pick tasks, execute them, and return to the pool.

**Example (Windows thread pool / concept)**
```c
#include <windows.h>
#include <stdio.h>

DWORD WINAPI DoWork(LPVOID param) {
    int job = *(int*)param;
    printf("Job %d handled by thread %lu\n", job, GetCurrentThreadId());
    return 0;
}

int main() {
    int jobs[10];
    for (int i = 0; i < 10; i++) {
        jobs[i] = i;
        QueueUserWorkItem(DoWork, &jobs[i], WT_EXECUTEDEFAULT);
    }
    Sleep(1000); /* demo wait; real code uses synchronization */
    return 0;
}
```
Equivalent models: .NET `ThreadPool.QueueUserWorkItem(...)`, Java `ExecutorService`.

**Advantages**
- **Lower overhead:** avoids costly thread create/destroy per task.
- **Resource control:** limits runnable threads to available cores/resources, preventing time-slicing thrash.
- **Better responsiveness/throughput:** queued tasks start quickly on available workers.
- **Simpler load balancing/management:** work queue distributes tasks; submission is separated from execution.
- **Stability:** prevents exhaustion of memory/OS thread resources under bursts.

---

### 2b) Write a C program to implement parallel array summation using OpenMP. Compare the performance of sequential and parallel execution. (6 marks, L4, CO4)

**Program**
```c
#include <stdio.h>
#include <omp.h>

#define N 100000000
static double a[N];

int main(void) {
    for (int i = 0; i < N; i++)
        a[i] = 1.0;

    double seq_sum = 0.0;
    double t1 = omp_get_wtime();
    for (int i = 0; i < N; i++)
        seq_sum += a[i];
    double t2 = omp_get_wtime();

    double par_sum = 0.0;
    double t3 = omp_get_wtime();
    #pragma omp parallel for reduction(+:par_sum) schedule(static)
    for (int i = 0; i < N; i++)
        par_sum += a[i];
    double t4 = omp_get_wtime();

    printf("Sequential: sum = %.0f, time = %.4f s\n", seq_sum, t2 - t1);
    printf("Parallel:   sum = %.0f, time = %.4f s, threads = %d\n",
           par_sum, t4 - t3, omp_get_max_threads());
    printf("Speedup = %.2f\n", (t2 - t1) / (t4 - t3));
    return 0;
}
```

**Compile/run**
```bash
gcc -fopenmp sum.c -o sum
./sum
```

**Performance comparison**

| Aspect | Sequential | Parallel (OpenMP) |
|---|---|---|
| Execution | 1 thread performs all N additions | Loop iterations split across threads; each computes a partial sum |
| Correctness | Straightforward | Requires `reduction(+:par_sum)` to avoid race on `sum` |
| Time | `Tseq` | `Tpar ~= Tseq/p + overhead` |
| Overhead | None | Fork/join, scheduling, synchronization, cache effects |
| Speedup | 1x | `S = Tseq/Tpar`; ideal near `p`, limited by memory bandwidth/Amdahl overhead |
| When better | Small N (overhead dominates) | Large N with enough work per thread |

**Comment**
- For large N, parallel execution is usually faster.
- For small N, thread management overhead may make parallel version slower.

---

### 2c) Explain the concept of livelock in parallel programming with a suitable example. (5 marks, L2, CO5)

**Definition**
- Livelock is a situation where threads/processes are not blocked, but they continuously change state in response to each other and make **no progress**.

**Livelock vs deadlock**
- **Deadlock:** threads are stuck waiting (no state change).
- **Livelock:** threads are active/busy but keep retrying/recovering forever.

**Cause**
- Over-polite or symmetric recovery logic (both threads back off and retry in same pattern).
- Busy-wait retries without coordination.

**Example (two threads trying to acquire two locks)**
```c
// Thread T1                         // Thread T2
lock(A);                             lock(B);
while (!try_lock(B)) {               while (!try_lock(A)) {
    unlock(A);   /* be polite */         unlock(B);
    /* retry */                          /* retry */
}                                    }
work();
unlock(B); unlock(A);                unlock(A); unlock(B);
```
T1 holds A and sees B busy, so it releases A. T2 holds B and sees A busy, so it releases B. Both retry at the same time repeatedly; both keep running, but neither enters the critical section.

**Another example**
- Two people in a hallway both step left/right in the same direction repeatedly, so neither passes.

**Prevention/fix**
- Use consistent lock ordering (always lock A then B).
- Add random/exponential back-off before retry.
- Use timeout + arbitration/priority.
- Avoid symmetric retry logic.
- Use blocking primitives or queues where appropriate.

---

### 3a) Illustrate the process of creating threads using Microsoft .NET Framework. (4 marks, L3, CO3)

.NET (C#) creates managed threads using `System.Threading.Thread`.

**Steps**
1. Add `using System.Threading;`.
2. Define a method matching a thread delegate (`ThreadStart` for no argument, `ParameterizedThreadStart` for one object argument).
3. Create a `Thread` object with that delegate.
4. Set properties if needed (`Name`, `IsBackground`, `Priority`).
5. Call `Start()` to run; call `Join()` if the main thread must wait.

**Example (C#)**
```csharp
using System;
using System.Threading;

class Demo {
    static void Worker() {
        Console.WriteLine("Worker running on thread " +
                          Thread.CurrentThread.ManagedThreadId);
    }

    static void WorkerObj(object msg) {
        Console.WriteLine("Message: " + msg);
    }

    static void Main() {
        Thread t1 = new Thread(new ThreadStart(Worker));
        t1.Name = "Worker-1";
        t1.Priority = ThreadPriority.Normal;
        t1.Start();

        Thread t2 = new Thread(new ParameterizedThreadStart(WorkerObj));
        t2.Start("hello from Main");

        t1.Join();
        t2.Join();
    }
}
```

**Notes**
- `ThreadPool.QueueUserWorkItem(...)` is preferred for short tasks.
- Use `lock`/`Monitor` for synchronization.
- Managed .NET threads are mapped to OS threads.

---

### 3b) Analyze static, dynamic, guided, and runtime loop scheduling in OpenMP. (6 marks, L4, CO4)

OpenMP clause: `schedule(kind[, chunk])` used with `#pragma omp for`.

| Schedule | How iterations are assigned | Overhead | Load balance | Best for |
|---|---|---|---|---|
| **static** | Iterations divided into fixed chunks (default roughly N/p) assigned at start in round-robin. | Lowest | Poor if iteration costs vary | Uniform/equal work per iteration; predictable locality. |
| **dynamic** | Threads request next chunk (default 1) from a shared queue at runtime when free. | Higher (runtime dispatch/synchronization) | Good | Uneven/unknown iteration cost. |
| **guided** | Dynamic, but chunk size starts large and shrinks (`~remaining/threads`) down to `chunk`. | Medium | Good, fewer dispatches than dynamic | Uneven workloads where large chunks reduce overhead. |
| **runtime** | Determined at run time by `OMP_SCHEDULE` (or `omp_set_schedule`). | Depends | Depends | Tuning without recompiling. |

**Example**
```c
#pragma omp parallel for schedule(static, 4)
for (int i = 0; i < N; i++) work_equal(i);

#pragma omp parallel for schedule(dynamic, 2)
for (int i = 0; i < N; i++) work_uneven(i);

#pragma omp parallel for schedule(guided, 1)
for (int i = 0; i < N; i++) work_uneven(i);

#pragma omp parallel for schedule(runtime)
for (int i = 0; i < N; i++) work(i);
```

Run with runtime schedule:
```bash
export OMP_SCHEDULE="dynamic,4"
```

**Analysis**
- `static` gives lowest overhead and good cache locality, but can leave threads idle when one chunk is heavy.
- `dynamic` balances load but can cause queue contention; very small chunks increase overhead, very large chunks reduce balance.
- `guided` is a compromise: large chunks first, then smaller chunks for balance.
- `runtime` defers the decision to execution time for easy tuning.

---

### 3c) Discuss the ABA problem in non-blocking algorithms with a suitable example. (5 marks, L2, CO5)

**Context**
- Non-blocking/lock-free algorithms use atomic CAS: `CAS(addr, expected, new)` succeeds only if the value is still `expected`.

**ABA problem**
- Thread T1 reads value `A` and plans to CAS from `A` to `X`.
- Before T1 executes CAS, Thread T2 changes the value `A -> B -> A` (or removes/reinserts a node with same address reused).
- T1's CAS sees `A` and succeeds, but the underlying state has changed, causing corruption.

**Lock-free stack example**
```c
/* broken lock-free pop idea */
Node *oldTop = atomic_load(&top);   /* T1 reads A */
Node *next   = oldTop->next;        /* next = B */

/* T2 pops A, pops B, pushes A back; B may be freed/reused */
/* top is now A again, but structure changed */

atomic_compare_exchange(&top, &oldTop, next);
/* succeeds because top is A, but incorrectly sets top to stale B */
```

**Sequence**
- Initial stack: `A -> B -> C` (top = A).
- T1 reads top=A, next=B.
- T2 pops A, pops B, pushes A back: stack becomes `A -> C`.
- T1 CAS succeeds (top is still A) and sets top = B, which is wrong/stale.

**Why dangerous**
- Causes silent memory corruption and is hard to reproduce.

**Solutions**
- **Version/tagged pointer:** pair pointer with a counter `(ptr, version)` and use double-width CAS (`cmpxchg8b/16b`); A(version 1) != A(version 2).
- **Hazard pointers:** defer reclamation while any thread may reference a node.
- **Garbage collection / epoch-based reclamation:** do not reuse/free memory while references exist.
- **LL/SC** on architectures that provide it (has related constraints).