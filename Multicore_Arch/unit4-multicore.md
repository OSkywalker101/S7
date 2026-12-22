<!-- Slide number: 1 -->
Open MP: A Portable Solution For Threading:

<!-- Slide number: 2 -->
OpenMP
OpenMP stands for Open Multi-Processing.
It is an API (Application Programming Interface) used to develop multithreaded applications.
It supports parallel programming using multiple threads.
It supports:
C
C++
Fortran
It provides a simple way to convert sequential programs into parallel programs.
It is mainly used in shared-memory multiprocessor systems.

<!-- Slide number: 3 -->
Need of OpenMP
Without OpenMP, programmers need to manually handle:
Creating threads.
Initializing threads.
Assigning tasks to threads.
Synchronizing threads.
Managing workload among threads.
Destroying threads after execution.
With OpenMP:
The programmer simply specifies which part of the program should execute in parallel.
The compiler and OpenMP runtime library manage the threads.
Reduces programming complexity.
Improves utilization of multiple CPU cores.

<!-- Slide number: 4 -->
OpenMP Programming Model
OpenMP provides the following features:
Compiler Directives: Instructions that tell the compiler which code should execute in parallel.
Runtime Library Functions: Functions used to control and manage parallel execution.
Environment Variables: Used to configure parallel execution, such as the number of threads.
Compiler Pragmas: Special instructions written in the source code to enable parallelism.
#pragma omp parallel
{
    printf("Hello from thread\n");
}

Here, the compiler recognizes the OpenMP directive and executes the block using multiple threads.

<!-- Slide number: 5 -->
 OpenMP – Simple Parallelization
One of the main advantages of OpenMP is that a loop can be parallelized by adding just one directive.
Example:
#pragma omp parallel for

for (i = 0; i < 10; i++)
{
    printf("%d\n", i);
}
#pragma omp parallel for is an OpenMP directive.
It tells the compiler to execute the loop in parallel.
Different iterations are distributed among multiple threads.
Each thread executes a portion of the loop.
OpenMP manages thread creation and execution.

<!-- Slide number: 6 -->
Example – RGB to Grayscale Conversion
An RGB image contains three color components:
Red
Green
Blue
Each pixel has three color values.
Grayscale conversion combines these three values into one intensity value.
Formula:
Gray = (R x 0.299)+(Gx0.587)+(Bx0.114)

Example code:
#pragma omp parallel for

for (i = 0; i < numPixels; i++)
{
    pGrayScaleBitmap[i] =
       (unsigned BYTE)(
       pRGBBitmap[i].red * 0.299 +
       pRGBBitmap[i].green * 0.587 +
       pRGBBitmap[i].blue * 0.114);
}

Each loop iteration processes one pixel.
Different threads process different pixels.
Every pixel can be converted independently.
Therefore, this loop is suitable for parallel execution.

<!-- Slide number: 7 -->
Work-Sharing in OpenMP
Work-sharing means distributing a task among multiple threads.
OpenMP divides the work into smaller portions.
Each thread executes its assigned portion.
This allows multiple parts of a program to execute simultaneously.
Work-sharing with the for construct:
The loop iterations are divided among multiple threads.
Each thread executes a subset of iterations.
OpenMP manages the distribution of iterations.
Example:
#pragma omp parallel for
for (i = 0; i < 100; i++)
{
    a[i] = i * 2;
}
Here, 100 iterations are distributed among available threads.

<!-- Slide number: 8 -->
Advantages of OpenMP
Easy to learn and implement.
Reduces manual thread management.
Supports C, C++ and Fortran.
Makes better use of multi-core processors.
Improves execution time for suitable parallel tasks.
Portable across supported platforms and compilers.
Existing sequential programs can often be parallelized with minimal code changes.

<!-- Slide number: 9 -->
Restrictions on OpenMP Parallel Loops
In the OpenMP 2.5 specification, loops must satisfy certain conditions to be parallelized.
Loop variable
Must be a signed integer.
Unsigned integers are not allowed under the stated restriction.
2.Comparison operation
Must use <, <=, > or >=.
The comparison limit must be a loop-invariant integer.
3. Increment or decrement
Must use integer addition or subtraction.
The increment/decrement value must remain constant.
4. Direction of iteration
For < or <=, the loop variable must increment.
For > or >=, the loop variable must decrement.
5.Single entry and single exit
Control should not jump into or out of the loop.
break and goto must not jump outside the loop.
Exceptions must be handled within the loop.

<!-- Slide number: 10 -->
Challenges in Threading a Loop
Threading a loop means distributing independent loop iterations among multiple threads.
These threads execute simultaneously on multiple CPU cores.
In sequential execution, loop iterations execute one after another.
In parallel execution, iterations may execute in any order.
This change in execution order can cause problems if iterations depend on each other.
Major challenges:
Loop-carried dependence.
Data-race conditions.

<!-- Slide number: 11 -->
Loop-Carried Dependence

Loop-carried dependence occurs when one iteration of a loop depends on the result of another iteration.
A statement in one iteration accesses a memory location.
A statement in a later iteration accesses the same location.
The execution order must be maintained to get the correct result.
Such loops cannot be directly parallelized using parallel for.

Example:
for (i = 1; i < 5; i++)
{
    a[i] = a[i-1] + 2;
}

Iteration 1 calculates a[1] using a[0].
Iteration 2 calculates a[2] using a[1].
Iteration 3 calculates a[3] using a[2].
Therefore, each iteration depends on the previous iteration.

<!-- Slide number: 12 -->

![](Picture2.jpg)
Data dependence occurs when two statements (S1 and S2) access the same memory location (L).
Two conditions must be satisfied:
Both statements must reference the same memory location (L).
Statement S1 must access the location before statement S2.
The execution of one statement may affect the result of another statement.
Table 6.1 shows three cases of loop-carried dependences with dependence distance d,where 1 ≤ d ≤ n, and n is the loop upper bound.

<!-- Slide number: 13 -->
Data dependence can occur in two ways:
1. Loop-Carried Dependence
S1 accesses memory location L in one iteration.
S2 accesses the same memory location in a subsequent iteration.
Dependence exists between different loop iterations.
Parallel execution may produce incorrect results.
2. Loop-Independent Dependence
S1 and S2 access the same memory location within the same loop iteration.
S1 executes before S2.
Dependence exists due to the order of statements within the loop iteration.
The execution order of statements must be maintained.
Types of Data Dependence
1. Flow Dependence (Read After Write – RAW)
S1 writes data into memory location L.
S2 reads the same memory location.
S2 depends on the value written by S1.
2. Output Dependence (Write After Write – WAW)
Both S1 and S2 write to the same memory location.
Final value depends on execution order.
3. Anti-Dependence (Write After Read – WAR)
S1 reads a memory location.
S2 writes to the same memory location.

<!-- Slide number: 14 -->
Loop-Independent Dependence
Loop-independent dependence occurs when two statements within the same loop iteration depend on each other.
Both statements execute during the same iteration.
One statement must execute before the other.
The dependency does not involve different iterations.
Example:
for (i = 0; i < 5; i++)
{
    x = i + 10;   // S1
    y = x * 2;    // S2
}
Example of Loop-Carried Dependence
Consider the following program:
x[0] = 0;
y[0] = 1;

#pragma omp parallel for private(k)
for (k = 1; k < 100; k++)
{
    x[k] = y[k-1] + 1;  // S1
    y[k] = x[k-1] + 2;  // S2
}
S1 calculates the value of x.
S2 uses the value of x.
S2 must execute after S1.
However, different loop iterations can execute independently if x is private to each iteration.
S1 calculates x[k] using y[k-1].
S2 calculates y[k] using x[k-1].
The next iteration needs the values calculated by the previous iteration.
Therefore, there is loop-carried dependence.
If iterations execute simultaneously, required values may not be ready.
Incorrect parallelization
Simply adding #pragma omp parallel for does not guarantee correct execution.

<!-- Slide number: 15 -->
How to Overcome Loop-Carried Dependence?
Two approaches:
1. Loop Strip-Mining Transformation
Divide the original loop into smaller groups of iterations.
Identify independent portions of work.
Execute those independent portions in parallel.
2. Parallel Sections
Divide the loop into separate sections.
Each section is assigned to a different thread.
Ensure that dependencies between sections are handled correctly.
The objective is to restructure the loop so that independent work can execute in parallel.

<!-- Slide number: 16 -->
Loop Strip-Mining Transformation
What is Strip-Mining?
Strip-mining is a loop transformation technique.
It divides a large loop into smaller blocks or groups.
Each group can be processed separately.
It can help expose parallelism in suitable algorithms.
Example:
The original loop contains 99 iterations.
The value at iteration 49 is calculated in advance.
The loop is divided into two groups.
Each group executes sequentially.
The two groups can execute in parallel.

<!-- Slide number: 17 -->
Data-Race Conditions
A data race occurs when multiple threads access the same memory location simultaneously, at least one access is a write, and proper synchronization is absent.

Multiple threads access a shared variable.
More than one thread attempts to modify the same variable.
The final result may depend on the execution order.
This can produce unpredictable or incorrect results.
Example:
int x;

#pragma omp parallel for
for (k = 0; k < 80; k++)
{
    x = k * 2;
    printf("%d\n", x);
}
Here:
All threads share the variable x.
Multiple threads update x.
One thread may overwrite the value assigned by another thread.
This creates a data race.

<!-- Slide number: 18 -->
How to Avoid Data-Race Conditions?
Two methods
1. Privatization
Each thread gets its own private copy of a variable.
One thread cannot overwrite another thread's private value.
Useful for temporary variables.
Example:
#pragma omp parallel for private(x)
for (k = 0; k < 80; k++)
{
    x = k * 2;
    printf("%d\n", x);
}
Here, each thread maintains its own copy of x.

<!-- Slide number: 19 -->
2. Synchronization
Controls access to shared resources.
Ensures that only permitted threads access shared data at a time.
Mutexes and critical sections are examples of synchronization mechanisms.
Privatization vs Synchronization
| Privatization | Synchronization |
| --- | --- |
| Gives each thread its own variable copy. | Controls access to shared variables. |
| Avoids sharing of temporary data. | Coordinates access to shared data. |
| Reduces data conflicts. | Prevents conflicting simultaneous updates. |
| Example: private(x) | Example: critical, mutex |

<!-- Slide number: 20 -->
Tools to Detect Data Races
Data races are sometimes difficult to identify.
Programs may work correctly in one execution and fail in another.
Testing alone may not reveal every race condition.
Special debugging tools help detect these problems.
Tool
Intel Thread Checker.
It was available as an add-on to Intel VTune Performance Analyzer.
It helps identify threading errors and data-race conditions.

<!-- Slide number: 21 -->
Managing Shared and Private Data
In multithreaded programming, data is classified as shared or private.
OpenMP provides clauses to control how variables are accessed by threads.
The programmer must specify which variables should be shared and which should be private.
Proper data management is important for:
Program correctness.
Avoiding data races.
Improving performance
Private Data
Each thread gets a separate copy of the variable.
Changes made by one thread do not affect other threads' copies.
Private copies become undefined when the parallel region exits.
Shared Data
All threads access the same memory location.
Changes made by one thread are visible to other threads.
May cause data races if multiple threads update the variable simultaneously.

<!-- Slide number: 22 -->
Default Data-Sharing Rules in OpenMP
By default, variables in a parallel region are shared, with three exceptions:
Loop Index
The loop index in a parallel for loop is private.
Example: k in for(k=0; k<100; k++).
2. Local Variables
Variables declared inside the block of a parallel region are private.
3.Variables Specified in Clauses
Variables listed in private, firstprivate, lastprivate, or reduction clauses are treated as private.

<!-- Slide number: 23 -->
Ways to Declare Variables as Private
OpenMP provides three ways to make variables private:
Using OpenMP Clauses
Private :Creates a separate copy for each thread.
Firstprivate : Creates a private copy initialized with the original value.
Lastprivate: Copies the value from the last logical iteration to the original variable.
Reduction: Combines private results from threads into one final result.
2. Using threadprivate Directive
Used to make global variables private for each thread.
3. Declaring Variables Inside the Parallel Region
Variables declared inside the parallel block are private by default.
Static variables are not private in this way.

<!-- Slide number: 24 -->
Example of Shared Variable Problem
#pragma omp parallel for
for (k = 0; k < 100; k++)
{
    x = array[k];
    array[k] = do_work(x);
}

Solution Using Private Clause
#pragma omp parallel for private(x)
for (k = 0; k < 100; k++)
{
    x = array[k];
    array[k] = do_work(x);
}

Variable x is shared by default.
All threads access the same memory location for x.
One thread may write to x while another thread is reading or writing it.
This can create a data race.
The program may produce incorrect results.
Problem: Shared variable x
private(x) creates a separate copy of x for every thread.
Each thread works with its own copy.
Threads cannot overwrite each other's temporary values.
This eliminates the race on x.

<!-- Slide number: 25 -->
Loop Scheduling and Partitioning
Loop scheduling means distributing loop iterations among multiple threads.
Loop partitioning divides the iterations into smaller chunks.
The main objective is to achieve load balancing.
All CPU cores should remain busy as much as possible.
Scheduling overhead, context switching and synchronization should be minimized.
Why is scheduling ?
Some loop iterations may take more time than others.
Some threads may finish earlier than others.
Faster threads may remain idle while waiting for slower threads.
Proper scheduling improves processor utilization.

<!-- Slide number: 26 -->
Types of Loop Scheduling in OpenMP
OpenMP provides four scheduling schemes:
Static scheduling.
Dynamic scheduling.
Guided scheduling.
Runtime scheduling.
The programmer can select a scheduling scheme using the schedule clause.

![](Picture6.jpg)
#pragma omp for schedule(kind, chunk_size)

kind specifies the scheduling type.
chunk_size specifies the number of iterations assigned in each chunk.

<!-- Slide number: 27 -->
Static Scheduling
Loop iterations are divided into approximately equal-sized chunks.
Each thread receives its assigned chunk.
Distribution is generally done before execution.
Suitable when all iterations require approximately equal execution time.
Reduces scheduling overhead.
Example:
#pragma omp parallel for schedule(static)
for (k = 0; k < 1000; k++)
{
    do_work(k);
}
Assume there are two threads:
1000 iterations – 2 threads
Thread 1
0–499
500 iterations
Thread 2
500–999
500 iterations
Advantages: Simple and low scheduling overhead.
Limitation: Not suitable when iterations have highly different execution times.

<!-- Slide number: 28 -->
Dynamic Scheduling
Loop iterations are divided into smaller chunks.
An internal work queue is used.
Each thread receives a chunk when it becomes available.
After completing its assigned chunk, the thread requests another chunk.
Suitable when iteration execution times vary.
Example:
#pragma omp parallel for schedule(dynamic, 16)
for (k = 0; k < 100; k++)
{
    do_work(k);
}

Chunk size = 16.
Threads initially receive 16 iterations each.
After finishing, they request more iterations.
The last chunk may contain fewer than 16 iterations.

Advantages: Better load balancing

Limitation: More scheduling overhead because threads repeatedly request work.

<!-- Slide number: 29 -->
Guided Scheduling
Similar to dynamic scheduling.
Initially assigns large chunks of iterations.
Chunk size gradually decreases as execution progresses.
Reduces the number of requests to the work queue.
The optional chunk size specifies the minimum chunk size.

Example:
#pragma omp parallel for schedule(guided, 8)
for (k = 0; k < 800; k++)
{
    do_work(k);
}

Advantages:
Provides load balancing.
Reduces scheduling overhead compared with dynamic scheduling in many cases.
Useful when iteration execution times vary.

<!-- Slide number: 30 -->
Runtime Scheduling
The scheduling type is selected at runtime.
Uses the OMP_SCHEDULE environment variable.
Allows users to change the scheduling method without modifying the source code.

Example:
export OMP_SCHEDULE=dynamic,16

#pragma omp parallel for schedule(runtime)
for (k = 0; k < 1000; k++)
{
    do_work(k);
}

The environment variable specifies dynamic scheduling.
Chunk size is 16.
The runtime library uses these settings during execution.

<!-- Slide number: 31 -->
Chunk Size and Performance
Chunk size specifies the number of loop iterations assigned to a thread at a time.
Large chunk size means fewer requests for work.
Small chunk size means more requests for work.
Smaller chunks can improve load balancing.
However, they increase scheduling overhead.
Choosing an appropriate chunk size is important for performance.

Very small chunks may reduce performance because of increased work-queue overhead.

<!-- Slide number: 32 -->
False Sharing
False sharing occurs when different threads access different variables or array elements that are located in the same cache line.
Threads do not actually share the same variable.
However, the processor cache-coherence mechanism operates on entire cache lines.
When one thread modifies its data, another thread's copy of that cache line may be invalidated.
This causes unnecessary cache-line invalidations and reduces performance.
Example from the textbook:
float x[1000], y[1000];

#pragma omp parallel for schedule(dynamic, 8)
for (k = 0; k < 1000; k++)
{
    x[k] = cos(k)*x[k] + sin(k)*y[k];
}
How to Reduce False Sharing?
Example:
Dual-core processor system.
Cache line size = 64 bytes.
Each float occupies 4 bytes.
Chunk size = 8.
Each chunk accesses 8 × 4 = 32 bytes of array x.
Two chunks may occupy the same cache line.
Different threads modifying these chunks can cause cache-line invalidations.
Solution:
Change the chunk size from 8 to 16.
#pragma omp parallel for schedule(dynamic, 16)
16 × 4 = 64 bytes.
One chunk occupies one 64-byte cache line, assuming suitable alignment.
This can reduce false sharing in the illustrated situation.

<!-- Slide number: 33 -->
Effective Use of Reductions

A reduction combines multiple values into a single final value.

Commonly used in loops that calculate:
Sum
Product
Logical AND/OR
Bitwise operations
Reduction operations are often found in performance-critical loops.
Example – Sequential Sum
sum = 0;
for (k = 0; k < 100; k++) {
    sum = sum + func(k);
}
The loop calculates the sum of func(k) for 100 iterations.
Each iteration updates the variable sum.
This creates a loop-carried dependence on sum.
Directly executing the loop in parallel may cause a data race.

<!-- Slide number: 34 -->
Performing Reduction in Parallel
Divide the loop iterations among threads.
Each thread calculates a partial sum using a private variable temp.
Example using two threads:
// Thread 0
temp = 0;
for (k = 0; k < 50; k++)
    temp = temp + func(k);

// Thread 1
temp = 0;
for (k = 50; k < 100; k++)
    temp = temp + func(k);
Each thread calculates its partial result independently.
The partial sums are combined to obtain the final result.
Combining Partial Results
Each thread updates the shared variable sum with its partial result.
A lock or critical section protects the update.
This prevents multiple threads from updating sum simultaneously.
The final result is obtained by adding all partial sums.

<!-- Slide number: 35 -->
OpenMP Reduction Clause
Managing shared and private copies manually requires synchronization.
Locks inside the parallel loop can introduce overhead.
OpenMP provides the reduction clause to simplify this process.
It creates private copies and combines their results automatically.

OpenMP Reduction Example
sum = 0;

#pragma omp parallel for reduction(+:sum)
for (k = 0; k < 100; k++) {
    sum = sum + func(k);
}

reduction(+:sum) specifies addition as the reduction operation.
Each thread gets a private copy of sum.
Each thread calculates its partial sum.
At the end, OpenMP combines the partial sums.
The final result is stored in the original variable sum.

<!-- Slide number: 36 -->

![](Picture2.jpg)

<!-- Slide number: 37 -->
Working of Reduction
OpenMP creates a private copy of the reduction variable for each thread.
Each private copy is initialized with the operator's specified initial value.
Each thread performs the reduction operation independently.
At the end of the loop or region, the private results are combined.
The original reduction variable is updated with the final result.
Note
The original reduction variable becomes undefined when the first thread reaches the reduction region.
It remains undefined until the reduction computation is completed.
If nowait is used, the variable remains undefined until a barrier synchronization ensures all threads have completed the reduction.
The order in which values are combined is unspecified.
Therefore, sequential and parallel executions may not produce bit-identical results.
Limitations of Reduction
Reduction operations must be mathematically associative and commutative for the parallel approach described in the textbook.
The order of combining values is not guaranteed.
Floating-point calculations may produce slightly different results.
Side effects, such as floating-point exceptions, may also differ.

<!-- Slide number: 38 -->
Minimizing Threading Overhead
Threading overhead is the extra time required to manage threads.
Creating, suspending, resuming and synchronizing threads consume time.
These operations do not directly perform the actual application task.
Excessive threading overhead can reduce program performance.
How does OpenMP reduce overhead?
Uses the Fork-Join execution model.
Creates a team of threads for parallel execution.
Distributes work among threads.
Reuses existing threads instead of repeatedly creating new ones.

<!-- Slide number: 39 -->
The following table shows the measured overhead of different OpenMP constructs on a 4-way Intel Xeon processor running at 3 GHz.
Example: Dynamic Scheduling
#pragma omp parallel for schedule(dynamic)
for (int i = 0; i < 100; i++) {
    process(i);
}
Default chunk size is 1.
Threads repeatedly request small chunks of work.
This increases scheduling overhead.
Improved version:
#pragma omp parallel for schedule(dynamic,16)
for (int i = 0; i < 100; i++) {
    process(i);
}
Each thread receives 16 iterations at a time.
Reduces the number of scheduling operations.
In the textbook experiment, overhead decreases from 50 µs to 5 µs.

![](Picture2.jpg)
Most OpenMP constructs have low overhead.
schedule(dynamic) has comparatively high overhead.
The overhead depends on processor architecture, compiler and runtime configuration.

<!-- Slide number: 40 -->
Avoid Repeated Parallel Regions
Solution – Use a Single Parallel Region
Instead of creating two separate parallel regions, combine both loops inside one parallel region.
Improved Code:
#pragma omp parallel
{
    #pragma omp for
    for (int k = 0; k < m; k++) {
        fn1(k);
        fn2(k);
    }

    #pragma omp for
    for (int k = 0; k < m; k++) {
        fn3(k);
        fn4(k);
    }
}
Consider the following code:
#pragma omp parallel for
for (int k = 0; k < m; k++) {
    fn1(k);
    fn2(k);
}

#pragma omp parallel for
for (int k = 0; k < m; k++) {
    fn3(k);
    fn4(k);
}
OpenMP creates or activates a team of threads for the first parallel region.
Threads execute the first loop.
At the end of the region, threads are suspended.
Another parallel region is entered for the second loop.
Threads are resumed to execute the second loop.
Problem:
Repeated entry and exit of parallel regions.
Unnecessary thread suspension and resumption.
Additional runtime overhead.
OpenMP creates a team of threads only once.
Threads divide and execute the first loop.
Threads proceed to the second loop.
The same thread team is reused.
Threads leave the parallel region after completing both loops.

<!-- Slide number: 41 -->
Suppose there are 4 threads and 2 sections:
Thread execution
Thread 1
Section A
Executes taskA()
Thread 2
Section B
Executes taskB()
Thread 3
Waits / available
Thread 4
Waits / available
actual assignment of sections to threads is controlled by the OpenMP runtime
Work-Sharing Sections
The sections construct distributes independent code blocks among threads.
Each section is executed exactly once.
Different sections can execute simultaneously.
Useful when an application contains independent tasks rather than only loops.
#pragma omp parallel
{
    #pragma omp sections
    {
        #pragma omp section
        {
            taskA();
        }

        #pragma omp section
        {
            taskB();
        }
    }
}
.

<!-- Slide number: 42 -->
Combining Work-Sharing For and Sections
#pragma omp parallel
{
    // Work-sharing loop
    #pragma omp for
    for (int k = 0; k < m; k++) {
        x = fn1(k) + fn2(k);
    }

    // Work-sharing sections
    #pragma omp sections private(y, z)
    {
        #pragma omp section
        {
            y = sectionA(x);
            fn7(y);
        }
        #pragma omp section
        {
            z = sectionB(x);
            fn8(z);
        }
    }
}
OpenMP creates a team of threads.
The first loop is divided among the threads.
After the loop, threads execute the sections.
Section A and Section B are assigned to threads.
Both sections can execute in parallel.
Benefits:
Only one parallel region is used.
Reduces repeated thread management overhead.
Supports both loop-based and task-based parallelism.

<!-- Slide number: 43 -->
Performance-oriented Programming
Performance-oriented programming means writing parallel programs that execute efficiently with minimum overhead and waiting time.
objectives:
Reduce unnecessary thread synchronization.
Minimize idle time of threads.
Avoid repeated thread creation and management.
Prevent race conditions and data corruption.
Improve utilization of multicore processors.
OpenMP provides:
Barrier and nowait
Single and master
Critical and atomic
Data-sharing clauses
Runtime functions

<!-- Slide number: 44 -->
Using Barrier and Nowait
A barrier is a synchronization point where all threads must wait until every thread reaches the same point.
working
Suppose four threads are executing a parallel program.
Thread execution
Thread 1
Execute assigned work
Wait at barrier
Thread 2
Execute assigned work
Wait at barrier
Thread 3
Execute assigned work
Wait at barrier
Thread 4
Execute assigned work
Wait at barrier
All threads reach barrier
All threads continue
Every thread must reach the barrier.
Faster threads wait for slower threads.
No thread proceeds beyond the barrier until all threads arrive.
Ensures that required operations are completed before the next stage.

<!-- Slide number: 45 -->
Explicit Barrier
Programmer manually inserts a barrier.
#pragma omp parallel
{
    // Some parallel operations

    #pragma omp barrier

    // All threads continue after synchronization
}
Implicit and Explicit Barriers
1. Implicit Barrier
OpenMP automatically inserts a barrier at the end of certain constructs.
Examples:
parallel for
sections
single
End of a parallel region
Example:
#pragma omp parallel for
for (int i = 0; i < 100; i++) {
    process(i);
}

// All threads complete the loop
// before proceeding

<!-- Slide number: 46 -->
Example – Explicit Barrier for Data Dependency
Problem:
Two threads calculate two different variables, y and z.
Both variables are required by the next parallel loop.
#pragma omp parallel shared(x, y, z) num_threads(2)
{
    int tid = omp_get_thread_num();

    if (tid == 0) {
        y = fn70(tid);
    }
    else {
        z = fn80(tid);
    }

    #pragma omp barrier

    #pragma omp for
    for (int k = 0; k < 100; k++) {
        x[k] = y + z + fn10(k) + fn20(k);
    }
}
OpenMP creates two threads.
Thread 0 calculates y.
Thread 1 calculates z.
Both threads reach the barrier.
They wait until both calculations are completed.
Both threads execute the next loop.
The loop uses the correct values of y and z.

### Notes:
OpenMP creates two threads.
Thread 0 calculates y.
Thread 1 calculates z.
Both threads reach the barrier.
They wait until both calculations are completed.
Both threads execute the next loop.
The loop uses the correct values of y and z.

<!-- Slide number: 47 -->
Nowait Clause
By default, work-sharing constructs have an implicit barrier at their end.
nowait removes this implicit barrier.
Threads do not have to wait for other threads to complete the construct.
Allows threads to continue with the next operation immediately.
Example:
#pragma omp parallel
{
    #pragma omp for nowait
    for (int k = 0; k < m; k++) {
        fn10(k);
        fn20(k);
    }
    #pragma omp sections
    {
        #pragma omp section
        {
            y = sectionD();
            fn70(y);
        }

#pragma omp section
        {
            z = sectionC();
            fn80(z);
        }
    }
}
Threads execute the first loop.
A thread that finishes its assigned iterations does not wait at the loop boundary.
It can proceed to the sections construct.
The sections are assigned to available threads.
The implicit barrier at the end of sections still applies.
Reduces thread waiting time.
Improves processor utilization.
Allows overlapping of independent work.

Note:Use nowait only when the next operation does not require unfinished results from the previous construct.

<!-- Slide number: 48 -->
Interleaving Single-thread and Multi-thread Execution
Serial and Parallel Execution Together
A real-world application may contain both serial and parallel operations.
Some operations depend on previous results.
Some input/output operations need to execute only once.
Some calculations can be distributed among multiple threads.
OpenMP provides:
| Construct | Function |
| --- | --- |
| single | Any one thread executes the code |
| master | Only master thread executes the code |
| barrier | All threads synchronize |
| nowait | Removes implicit waiting |

<!-- Slide number: 49 -->
Example:
#pragma omp parallel
{
    #pragma omp for
    for (int i = 0; i < 100; i++) {
        process(i);
    }

    #pragma omp master
    {
        read_input();
    }

    #pragma omp barrier

    #pragma omp single
    {
        print_message();
    }
}
All threads execute the parallel loop.
Only the master thread reads input.
All threads synchronize at the barrier.
One thread prints the message.
All threads synchronize at the end of single.
These constructs allow serial operations to be placed inside a larger parallel region, reducing repeated parallel-region overhead.

<!-- Slide number: 50 -->
Data Copy-in and Copy-out
When parallelizing a program, each thread may need a separate copy of a variable.
Copy-in: Initialize the private variable using the original variable's value.
Copy-out: Transfer the result of a private variable back to the original variable.
OpenMP provides four clauses:
Example: firstprivate
int x = 10;

#pragma omp parallel firstprivate(x)
{
    x = x + 5;
    printf("%d", x);
}
Each thread receives its own copy of x, initialized to 10.
Each thread independently changes its copy to 15.
| Clause | Purpose |
| --- | --- |
| firstprivate | Initializes private copies |
| lastprivate | Copies the last logical iteration's value back |
| copyin | Copies master thread's threadprivate value |
| copyprivate | Broadcasts a private value to other threads |

<!-- Slide number: 51 -->
lastprivate
int x = 0;

#pragma omp parallel for lastprivate(x)
for (int i = 0; i < 5; i++) {
    x = i * 10;
}
Output:
40
The value from the last logical iteration is copied back to the original variable.

<!-- Slide number: 52 -->
Protecting Updates of Shared Variables
Race Condition and Critical Section
Race Condition:
When multiple threads access and update the same shared variable simultaneously, the final result may become incorrect.
Example:
int count = 0;

#pragma omp parallel for
for (int i = 0; i < 100; i++) {
    count++;
}
Expected result: 100
Actual result: May be less than 100.
Solution: Critical Section
#pragma omp parallel for
for (int i = 0; i < 100; i++) {

    #pragma omp critical
    {
        count++;
    }
}
Only one thread enters the critical section at a time.
Other threads wait until the current thread exits.
Prevents simultaneous updates.

<!-- Slide number: 53 -->
Named and Unnamed Critical Sections
Unnamed Critical:
#pragma omp critical
{
    if (max < new_value)
        max = new_value;
}
No name is specified.
All unnamed critical regions share the same identity.
Can cause unnecessary serialization.
Named Critical:
#pragma omp critical(maxvalue)
{
    if (max < new_value)
        max = new_value;
}
A name is assigned.
Different named critical sections can execute simultaneously.
Useful for protecting different shared resources.

<!-- Slide number: 54 -->
Deadlock in Nested Critical Sections
A situation where a thread waits indefinitely for a resource that it cannot acquire.
Example:
void dequeue(NODE *node)
{
    #pragma omp critical(x)
    {
        node = node->next;
    }
}
void do_work(NODE *node)
{
    #pragma omp critical(x)
    {
        node->next->data = fn1(node->data);
        node = dequeue(node);
    }
}
Thread enters do_work().
Acquires critical lock x.
Calls dequeue().
dequeue() tries to acquire the same lock x.
The thread waits for itself to release the lock.
The function cannot complete.
Solution: Avoid entering the same critical section recursively. Move the necessary operation into the existing critical region rather than calling a function that tries to acquire the same lock.

<!-- Slide number: 55 -->
Atomic Construct
Protects a single supported update operation on a shared variable.
Ensures that the update is performed as one indivisible operation.
Prevents race conditions during that update.
Usually has lower overhead than a critical section.
Example:
Without atomic:
count++;
With atomic:
#pragma omp atomic
count++;

Working of count++
1. Read count
2. Add 1
3. Store updated count

Without atomic, two threads can interfere with these operations.With atomic, the update is protected

<!-- Slide number: 56 -->
Critical vs Atomic
| Critical | Atomic |
| --- | --- |
| Protects a block of code | Protects a supported memory operation |
| Can contain multiple statements | Generally one update statement |
| Serializes threads entering the same region | Allows independent updates to different locations |
| Suitable for complex operations | Suitable for simple updates |
| May have higher overhead | Usually lower overhead |
Example:
Critical:
#pragma omp critical
{
    count++;
    sum += value;
}
Atomic:
#pragma omp atomic
count++;
Prefer atomic when the operation fits the supported atomic syntax. Use critical when multiple operations must be protected together.

<!-- Slide number: 57 -->
Atomic Example – Array Updates
Update array elements safely when multiple threads may access the same location.
#pragma omp parallel for shared(y, idx)
for (k = 0; k < 8000; k++) {

    #pragma omp atomic
    y[idx[k]] += 8.0 * (k % 1000);
}
y is a shared array.
Multiple threads update elements of y.
Different threads may access the same element.
Atomic protects each individual update.
Updates to different elements can proceed concurrently.
Why not critical?
If a single critical section protects the entire array update, all threads must wait for one another, even when updating different elements.
Atomic allows more concurrency.

<!-- Slide number: 58 -->
Intel Taskqueuing Extension to OpenMP
Task queuing allows a program to divide work into smaller independent tasks.
Tasks are placed in a work queue.
Available threads take tasks from the queue and execute them.
This helps distribute work dynamically among threads.
Main components:
Thread pool – group of available threads.
Work queue – stores tasks waiting for execution.
Enqueue – add a task to the queue.
Dequeue – remove a task from the queue for execution.

![](Picture4.jpg)
A parallel region creates a team of threads.
One selected thread starts executing the task-queue block.
When it encounters a task directive, the task is added to the work queue.
Other available threads take tasks from the queue.
Threads execute the assigned tasks.
Execution finishes when all queued tasks are completed.
Tasks may be executed by different threads, not necessarily the thread that created them.

<!-- Slide number: 59 -->

![](Picture2.jpg)
the taskq pragma triggers this sequence of actions:
1. Causes an empty queue to be created by the chosen thread TK
2. Enqueues each task that it encounters
3. Executes the code inside the taskq block as a single thread
The parallel taskq pragma directs the compiler to generate code to create a team of threads and an environment for the while loop toenqueue the units of work specified by the enclosed task pragma.
The captureprivate clause ensures that a private copy of the link pointer p is captured at the time each task is being enqueued, hence preserving the sequential semantics.

<!-- Slide number: 60 -->
OpenMP Library Functions
OpenMP provides two main ways to control parallel execution:
| Method | Purpose |
| --- | --- |
| Compiler directives (#pragma omp) | Tell the compiler which code to parallelize |
| Library functions | Allow the program to obtain or control thread information |
To get the number of threads.
To set the number of threads.
To identify the current thread.
To find the number of available processors.
To use OpenMP library functions, include:
#include <omp.h>

<!-- Slide number: 61 -->
Important OpenMP Library Functions

![](Picture7.jpg)
Thread numbering starts from 0.
The master thread has ID 0.
Outside a parallel region, omp_get_num_threads() returns 1.
omp_set_num_threads(4) requests four threads; the runtime may still be subject to runtime settings and system constraints.

<!-- Slide number: 62 -->
Example – Using OpenMP Functions
#include <stdio.h>
#include <omp.h>

int main()
{
    omp_set_num_threads(4);

    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        int total = omp_get_num_threads();

        printf("Thread ID: %d, Total threads: %d\n",
               tid, total);
    }

    return 0;
}

omp_set_num_threads(4) requests four threads.
parallel creates a team of threads.
Each thread obtains its own ID using omp_get_thread_num().
Each thread obtains the team size using omp_get_num_threads().
All threads print their information.

<!-- Slide number: 63 -->
Drawbacks of Manually Dividing Work
| Thread | Starting index | Ending index (exclusive) |
| --- | --- | --- |
| Thread 0 | 0 | 2000 |
| Thread 1 | 2000 | 4000 |
| Thread 2 | 4000 | 6000 |
| Thread 3 | 6000 | 8000 |
int ElementsPerThread = 8000 / num_thds;

int Tid = omp_get_thread_num();

int LowBound = Tid * ElementsPerThread;

int UpperBound = LowBound + ElementsPerThread;

for (k = LowBound; k < UpperBound; k++)
{
    DataProcess(x[k]);
}
Suppose there are 8,000 elements and 4 threads.
Shortcomings:
Work is manually divided.
If the number of elements is not divisible by the number of threads, some elements may be missed.
Workload may become unbalanced if processing times differ.
Hard-coded thread counts reduce scalability.
Better approach: Use #pragma omp parallel for with an appropriate scheduling policy.

<!-- Slide number: 64 -->
OpenMP Environment Variables
Environment variables allow users to configure OpenMP execution without modifying the source code.
Two commonly used variables:

![](Picture7.jpg)
Example:
#pragma omp parallel for schedule(runtime)
for (int i = 0; i < 100; i++)
{
    process(i);
}
Here, the runtime scheduling policy can be controlled using OMP_SCHEDULE.

<!-- Slide number: 65 -->
Compilation of OpenMP Programs
To execute OpenMP programs:
An OpenMP-compatible compiler is required.
OpenMP support must be enabled during compilation.
The compiler links the required OpenMP runtime libraries.
Example using GCC:
gcc -fopenmp program.c -o program
Example using Intel compiler:
Windows: /Qopenmp
Linux: -qopenmp (option names vary by compiler version)
What happens if OpenMP is not enabled?
OpenMP directives may be ignored.
The program can execute sequentially.
OpenMP library function calls still require the appropriate library to be linked.
The same source code can often be compiled in parallel or sequential mode by changing compiler options.

### Notes:

<!-- Slide number: 66 -->
Conditional Compilation
Conditional compilation checks whether OpenMP support is enabled.
#ifdef _OPENMP

printf("OpenMP is enabled\n");

#else

printf("OpenMP is not enabled\n");

#endif
_OPENMP is defined by an OpenMP-enabled compiler.
If it is defined, the OpenMP-specific code is compiled.
Otherwise, the alternative code is compiled.

![](Picture4.jpg)

![](Picture6.jpg)

### Notes:
Conditional Compilation
Conditional compilation checks whether OpenMP support is enabled.
#ifdef _OPENMP

printf("OpenMP is enabled\n");

#else

printf("OpenMP is not enabled\n");

#endif
Explanation:
_OPENMP is defined by an OpenMP-enabled compiler.
If it is defined, the OpenMP-specific code is compiled.
Otherwise, the alternative code is compiled.

<!-- Slide number: 67 -->
Debugging OpenMP Programs
Threads execute concurrently.
Execution order is unpredictable.
Race conditions may occur only occasionally.
Debugging tools can change thread scheduling.
Print statements may affect timing and hide synchronization problems.
Common problems:
Race conditions
Deadlocks
Missing barriers
Incorrect data-sharing clauses
Uninitialized private variables
Debugging – Step-by-Step Method
Identify the parallel region causing the problem.
Disable OpenMP directives and test the serial program.
Run with OpenMP enabled but only one thread.
Test at lower compiler optimization levels.
Check shared and private variables.
Check synchronization, barriers, and data dependencies.
Use an OpenMP-aware debugging or race-detection tool.
If the program fails even in serial mode, the problem may be in the ordinary program logic rather than parallel execution.

<!-- Slide number: 68 -->
Using default(none) to Find Errors
The default(none) clause forces the programmer to explicitly specify how variables are shared.
#pragma omp parallel for default(none)
    private(x, y) shared(a, b)
{
    // Parallel code
}
default(none) – no automatic data-sharing classification for variables that require a data-sharing attribute.
private(x,y) – each thread gets its own copy of x and y.
shared(a,b) – all threads access the same a and b.

Helps identify variables with incorrect data-sharing attributes.
Reduces accidental sharing.
Makes parallel code easier to understand and debug.

<!-- Slide number: 69 -->
Uninitialized Private Variables
A private variable gets a separate copy for each thread, but that copy is not automatically initialized with the original variable's value.
Example:
int count = 10;

#pragma omp parallel private(count)
{
    printf("%d\n", count);
}
The private copies of count have undefined values until initialized.
Solution
Use firstprivate when each thread needs an initial copy of the original value.
int count = 10;

#pragma omp parallel firstprivate(count)
{
    count++;
    printf("%d\n", count);
}
Each thread starts with count = 10 and then updates its own private copy.

<!-- Slide number: 70 -->
Using the if Clause for Serial Execution
The if clause can control whether a parallel construct executes in parallel.
Example 1:
#pragma omp parallel if(0)
{
    printf("Hello from thread %d\n",
           omp_get_thread_num());
}
Since the condition is false (0), the parallel region executes with one thread.
Example 2:
#pragma omp parallel for if(n >= 16)
for (int k = 0; k < n; k++)
{
    fn2(k);
}
If n >= 16, parallel execution is enabled.
If n < 16, the loop executes with one thread.

### Notes:

<!-- Slide number: 71 -->
Using Synchronization to Debug
Another debugging approach is to temporarily execute a suspicious section using synchronization constructs.

If the problem disappears inside a critical region, a race condition may be involved.
If the problem disappears when executed by one thread, investigate concurrent access and synchronization.
These are diagnostic techniques, not necessarily permanent fixes.
| Construct | Debugging purpose |
| --- | --- |
| critical | Allows only one thread at a time into the protected region |
| single | Allows one thread to execute the block |
| master | Allows only the master thread to execute the block |

<!-- Slide number: 72 -->
Factors Affecting OpenMP Performance
The performance of an OpenMP program depends on several factors:
Single-thread performance: How efficiently does the original sequential program run?
Parallel portion: What percentage of the program can execute simultaneously?
CPU utilization: Are all available processors doing useful work?
Load balancing: Is work distributed evenly among threads?
Synchronization overhead: How much time do threads spend waiting?
Thread management overhead: Creating, scheduling, and managing threads takes time.
Memory performance: Shared-memory conflicts and cache misses can reduce performance.
Resource limitations: Memory bandwidth and CPU resources can become bottlenecks.

How to Improve OpenMP Performance
Design an efficient parallel algorithm.
Optimize the sequential version first.
Identify independent tasks or loop iterations.
Distribute work evenly among threads.
Minimize unnecessary synchronization.
Reduce frequent transitions between serial and parallel regions.
Choose a suitable loop scheduling method.
Test performance with different thread counts.

 A good parallel program should work efficiently with different numbers of processors, not just one fixed number.

<!-- Slide number: 73 -->
Performance Analysis Using Profiling Tools
Profiling tools help identify where a parallel program spends its execution time
High CPU idle time – threads may be waiting or work may be unbalanced.
Excessive synchronization – threads may spend too much time waiting at barriers or locks.
Cache misses – data access may be inefficient.
False sharing – different threads may update separate variables that occupy the same cache line.
Memory bottlenecks – multiple threads may compete for memory bandwidth.