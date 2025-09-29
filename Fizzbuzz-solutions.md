
# Solution – FizzBuzz in Threads

## Step 1: Single-Threaded Implementation

We first write a function that plays the game with four players (Alice, Ben, Carla, Dan).

### Code

```cpp
#include <iostream>
#include <string>
#include <vector>

// Function to decide what to say for each number
std::string fizzbuzz(int n) {
    if (n % 15 == 0) return "fizzbuzz!";
    if (n % 3 == 0) return "fizz!";
    if (n % 5 == 0) return "buzz!";
    return std::to_string(n);
}

// Function that plays the game
void playGame(int limit) {
    std::vector<std::string> players = {"Alice", "Ben", "Carla", "Dan"};
    
    for (int i = 1; i <= limit; i++) {
        std::string word = fizzbuzz(i);
        std::cout << players[(i - 1) % players.size()] 
                  << " says " << word << std::endl;
    }
}

int main() {
    playGame(20); // play up to 20
    return 0;
}
```

### Explanation

* `fizzbuzz()` checks divisibility and returns the correct word.
* `playGame()` loops over numbers and assigns turns using `(i - 1) % players.size()`.
* The output matches the rules described.

---

## Step 2: Run the Game in a Separate Thread

Now we make the game run in its own thread, while the main thread just starts it and waits.

### Code

```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <string>

std::string fizzbuzz(int n) {
    if (n % 15 == 0) return "fizzbuzz!";
    if (n % 3 == 0) return "fizz!";
    if (n % 5 == 0) return "buzz!";
    return std::to_string(n);
}

void playGame(int limit) {
    std::vector<std::string> players = {"Alice", "Ben", "Carla", "Dan"};
    for (int i = 1; i <= limit; i++) {
        std::cout << players[(i - 1) % players.size()] 
                  << " says " << fizzbuzz(i) << std::endl;
    }
}

int main() {
    std::thread gameThread(playGame, 20); // run in a separate thread
    gameThread.join();                    // wait for the thread to finish
    return 0;
}
```

### Explanation

* `std::thread gameThread(playGame, 20);`
  Starts a new thread that runs `playGame(20)`.
* `join()` ensures the main program waits for the game to finish.
* Without `join()`, the program could terminate early and cause `std::terminate()`.

---

## Step 3 (Bonus): Each Player as Their Own Thread

Here’s how we can assign one thread per player.

### Code

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <vector>
#include <string>

std::mutex mtx;
std::condition_variable cv;
int turn = 0; // whose turn it is
int currentNum = 1; 

std::string fizzbuzz(int n) {
    if (n % 15 == 0) return "fizzbuzz!";
    if (n % 3 == 0) return "fizz!";
    if (n % 5 == 0) return "buzz!";
    return std::to_string(n);
}

void player(int id, const std::string& name, int numPlayers, int limit) {
    while (true) {
        std::unique_lock<std::mutex> lock(mtx);
        cv.wait(lock, [&] { return (turn % numPlayers == id) || currentNum > limit; });
        
        if (currentNum > limit) break;
        
        std::cout << name << " says " << fizzbuzz(currentNum) << std::endl;
        currentNum++;
        turn++;
        cv.notify_all();
    }
}

int main() {
    std::vector<std::string> players = {"Alice", "Ben", "Carla", "Dan"};
    int limit = 20;

    std::vector<std::thread> threads;
    for (int i = 0; i < players.size(); i++) {
        threads.emplace_back(player, i, players[i], players.size(), limit);
    }

    for (auto& t : threads) {
        t.join();
    }
    return 0;
}
```

### Explanation

* **Shared state:**

  * `currentNum` = the number being spoken.
  * `turn` = whose turn it is (0 = Alice, 1 = Ben, etc.).
* **Mutex + condition variable:**

  * Prevents multiple threads from printing at once.
  * Ensures only the correct player prints their turn.
* **Thread loop:**

  * Wait until it’s this player’s turn.
  * Print the number/fizz/buzz.
  * Increment `turn` and notify other threads.

---

## Key Learnings

* **Single-threaded version**: introduces control flow and modular functions.
* **Separate thread version**: shows how to start and join threads.
* **Per-player threads**: demonstrates synchronization, condition variables, and the importance of controlling execution order.

---
 **Summary:**
This exercise scales from a simple loop to a synchronized multithreaded system. It’s a playful but powerful way to explore thread basics, synchronization, and the challenges of coordinating concurrent tasks in C++.

---

