# deadlock && synchronization mechanisms && problems && solutions

### key

`dirty read`, `race conditions`, `atomic operations`

### deadlock

If a few threads write/read from a single resource, a situation may arise that is commonly referred to as a 'dirty read.' This involves deciding based on outdated values, which can lead to business errors. You need to synchronize threads that concurrently access a variable to solve this issue. The synchronization mechanism is called a 'lock,' where one thread reserves access to the variable while other threads wait. However, this mechanism can potentially generate a problem called a deadlock.

Synch example

     t1 -(1)-> resourceA
        -(2)-> resourceB

Asynch example

     t1 -(  1 )-> resourceA <-(wait)-
        -(wait)-> resourceB <-( 1  )- t2

example: _[1-Program_deadlock.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/1-Program_deadlock.cs)_

To prevent deadlocks you can few options like (1) `lock order`, (2) `avoid nested lock`, (3) `use atomic operations` or (4) `lock recognise mechanism`.

### [lock order]

example: _[2-Program_deadloc_sln1.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/2-Program_deadloc_sln1.cs)_

### [avoid nested lock]

example: _[2.2-Program_no_nested.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/2.2-Program_no_nested.cs)_

### [atomic operations]

An `atomic operation` refers to an indivisible and uninterruptible action in computer programming. It is an operation that is guaranteed to complete without being interfered with by other operations or threads. In other words, during an atomic operation, no other process or thread can observe an intermediate or incomplete state of the operation.

Atomic operations are crucial in multithreaded and concurrent programming environments, where multiple threads or processes can access shared resources concurrently. C# provide classes and methods (such as the 'Interlocked' class) that encapsulate these low-level atomic operations and make them easier to use. 

By using atomic operations, programmers can ensure that critical sections of code are executed without interference from other threads, leading to more predictable and reliable behavior in multithreaded applications.

The Interlocked class provides methods for performing `atomic operations` on `shared variables`. Atomic operations are operations that are performed as a single, uninterruptible unit, which helps prevent race conditions and ensures data consistency in multithreaded scenarios.

Some commonly used methods from the Interlocked class include:

/1/ Interlocked.`Increment`: Increments the specified variable and returns the new value.

/2/ Interlocked.`Decrement`: Decrements the specified variable and returns the new value.

/3/ Interlocked.`Exchange`: Replaces the value of a variable and returns the original value.

/4/ Interlocked.`CompareExchange`: Compares two values and replaces one if they are equal. It returns the original value.

**Interlocked class is specifically designed for simple atomic operations (int, long).** For more complex synchronization scenarios, you might need to use other synchronization mechanisms like `lock`s, `monitors`, or the newer `async` and `await` patterns depending on your requirements.

example: 

_[6-Program_no_atomic.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/6-Program_no_atomic.cs)_

_[7-Program_ok_atomic.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/7-Program_ok_atomic.cs)_

_[8-Program_perform_lock_vs_atom.cs](https://raw.githubusercontent.com/oleksiy5/parallel/main/deadlock_and_sln-v2/8-Program_perform_lock_vs_atom.cs)_


next Mutex, Monitor enrtr itp awiat /async
### [lock recognise mechanism]

Option 1 (lock ordering): It is crucial to avoid circular dependencies between resources. By ensuring a consistent order of resource acquisition, we can eliminate the possibility of deadlocks. 

Option 2 (recognition mechanism): Use a recognition mechanism to detect the locked status of the resource and periodically check if it is available.

(NO): A variable is problematic if we access them in a multithreaded environment. Even increasing a variable by 1 or adding variables by 1 is problematic. 
This is because the operation is not atomic. A simple variable incrementation is not an atomic operation.

NOTE: An atomic operation refers to an operation that is indivisible or uninterruptible from the perspective of other threads or processes in a concurrent environment. In the context of multithreading or parallel programming, an atomic operation ensures that it appears to occur instantaneously and that no other thread can observe an intermediate or partially completed state of the operation.

Atomic operations are essential for maintaining data consistency and avoiding race conditions in multi-threaded environments. Without atomicity, multiple threads accessing and modifying shared data simultaneously can lead to unpredictable and incorrect results.

(OK): In C#, the Interlocked class provides methods to perform atomic operations on variables. These operations ensure that multiple threads can safely interact with the shared variables without causing data corruption or race conditions.

examples: 
 - deadlock_and_sln
