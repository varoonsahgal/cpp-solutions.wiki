# Solutions: Managing a Thread in C++

This handout provides reference answers and explanations for the exercises on thread management, exceptions, and RAII.

---

## 1. Detaching a Thread

### Solution

```cpp
#include <iostream>
#include <thread>

void hello() {
    std::cout << "Hello, Thread!" << std::endl;
}

int main() {
    std::thread t(hello);
    t.detach();   // thread runs independently
}
```

### Explanation

* `detach()` makes the child thread run independently of the parent.
* The parent does not wait for the child.
* If the parent finishes before the child prints, the output may or may not appear.

---

## 2. Exception in Parent Thread (Broken Version)

### Code

```cpp
int main() {
    try {
        std::thread thr(hello);
        throw std::exception();
        thr.join();
    }
    catch (std::exception& e) {
        std::cout << "Exception caught\n";
    }
}
```

### Explanation

* When the exception is thrown, `thr.join()` is never called.
* The thread object is destroyed while still joinable.
* Its destructor calls `std::terminate()`.
* Result: Program aborts before reaching `"Exception caught"`.

---

## 3. Fix 1: Try/Catch with Manual Joins

### Solution

```cpp
int main() {
    std::thread thr(hello);

    try {
        // Some risky operation
        throw std::exception();

        thr.join();   // normal path
    }
    catch (std::exception& e) {
        std::cout << "Exception caught\n";

        if (thr.joinable()) {   // exception path
            thr.join();
        }
    }
}
```

### Explanation

* Thread created outside the `try`.
* Both the normal and exception paths call `join()`.
* Prevents `std::terminate()` from being triggered.
* Downsides: **duplicated code** and easy to forget a branch.

---

## 4. Fix 2: RAII with `thread_guard`

### Implementation

```cpp
class thread_guard {
    std::thread t;
public:
    explicit thread_guard(std::thread t_) : t(std::move(t_)) {}

    ~thread_guard() {
        if (t.joinable()) {
            t.join();
        }
    }

    thread_guard(const thread_guard&) = delete;
    thread_guard& operator=(const thread_guard&) = delete;
};

void hello() {
    std::cout << "Hello, RAII Thread!" << std::endl;
}

int main() {
    try {
        thread_guard tg(std::thread(hello));
        throw std::exception();  // even if exception thrown, join happens
    }
    catch (std::exception& e) {
        std::cout << "Exception caught safely\n";
    }
}
```

### Explanation

* `thread_guard` guarantees `join()` is called in the destructor.
* No duplicated code in multiple branches.
* Safer, cleaner, more idiomatic C++.

---

## 5. Fix 3: Using `std::jthread` (C++20+)

### Solution

```cpp
#include <iostream>
#include <thread>   // includes std::jthread in C++20

void hello() {
    std::cout << "Hello, jthread!" << std::endl;
}

int main() {
    try {
        std::jthread jt(hello);
        throw std::exception();   // no manual join needed
    }
    catch (std::exception& e) {
        std::cout << "Exception caught safely\n";
    }
}
```

### Explanation

* `std::jthread` automatically joins in its destructor.
* Removes the risk of forgetting `join()` or `detach()`.
* Also provides **cooperative cancellation** (stop tokens).

---

## Key Takeaways

* **Always ensure** a thread is joined or detached before destruction.
* **Naïve fix**: call `join()` in every control path.
* **RAII fix**: wrap the thread in a guard class → destructor handles cleanup.
* **Modern fix**: use `std::jthread` (C++20+) for automatic cleanup and cancellation support.

---

This solution sheet shows not just *what works*, but *why it works*, helping you build intuition about safe thread management in C++.

---

