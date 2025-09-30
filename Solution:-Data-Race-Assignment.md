Perfect — here’s a **solution handout** you can give students after they’ve completed the assignment. It walks through the reasoning, shows what happens under the hood, and presents two fixes.

---

# Solution: Data Race Assignment

---

## 1. Expected Behavior

If `counter` is incremented **100,000 times per thread**, then with `N` threads:

[
\text{Expected Final Value} = N \times 100,000
]

Example:

* With 4 threads → Expected = 400,000.

---

## 2. Observed Behavior

When you run the program with multiple threads, you may see results like:

```
Final counter = 396541
Final counter = 382102
Final counter = 400000
```

* Sometimes correct, often too low.
* As the number of threads increases, the error becomes more likely.

---

## 3. Why This Happens


Why does the program appear to give an incorrect result?

This code has all the conditions for a data race:

1. The global counter variable is shared between all the threads in the program

1. Multiple threads are accessing this memory location

1. There is no synchronization between the accesses to the memory location

There is a data race and we get undefined behaviour.

In this case, a thread can be interrupted between reading the old value of counter and writing the new value. This means that the increment is applied to an old value which has already been incremented by another thread. For example:

1. thread A sees the value of counter as 123 and starts incrementing it to 124.

1. thread B interrupts thread A. It sees the value of counter as 123 and increments it to 124.

1. thread A resumes and sets the value of counter to 124.

counter has been incremented twice, but its value has only increased from 123 to 124, when it should now be 125.

This causes the final value of counter to be much lower than it should be.

The culprit is the **data race**.

### Breakdown of `counter++`

In other words - this single line is **not atomic**. It actually expands to 3 steps:

1. Read the current value of `counter`.
2. Increment the value.
3. Write the new value back to memory.

If two threads interleave these steps:

* Thread A reads `counter = 10`.
* Thread B reads `counter = 10`.
* Thread A writes back `11`.
* Thread B writes back `11`.

➡️ Instead of `12`, the result is **11**. One increment is “lost.”

This explains the anomalous results.

---

## 4. Fixing the Data Race

### **Solution A: Use a Mutex**

Wrap the increment in a **lock** so only one thread at a time can update `counter`.

```cpp
#include <iostream>
#include <thread>
#include <mutex>

int counter = 0;
std::mutex m;

void increment() {
    for (int i = 0; i < 100000; i++) {
        std::lock_guard<std::mutex> lock(m);
        counter++;
    }
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    std::thread t3(increment);
    std::thread t4(increment);

    t1.join(); t2.join(); t3.join(); t4.join();

    std::cout << "Final counter = " << counter << std::endl;
}
```

✅ Guarantees correctness.
⚠️ Adds locking overhead — slower with many threads.

---

### **Solution B: Use an Atomic Variable**

`std::atomic<int>` ensures that `counter++` is performed atomically.

```cpp
#include <iostream>
#include <thread>
#include <atomic>

std::atomic<int> counter(0);

void increment() {
    for (int i = 0; i < 100000; i++) {
        counter++;
    }
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    std::thread t3(increment);
    std::thread t4(increment);

    t1.join(); t2.join(); t3.join(); t4.join();

    std::cout << "Final counter = " << counter << std::endl;
}
```

✅ Simpler and usually faster than using a mutex.
⚠️ Only works for single-variable operations.

---

## 5. Comparison

* **Unsynchronized**: Fast but wrong (undefined behavior).
* **Mutex**: Safe, but may be slower due to lock/unlock overhead.
* **Atomic**: Safe, typically faster for simple counters.

---

## 6. Key Lessons

* Data races occur because `counter++` is not atomic.
* Synchronization is essential when multiple threads share and modify data.
* Choose the right tool:

  * Use **mutexes** for protecting complex data structures.
  * Use **atomics** for simple counters/flags.

---


---


