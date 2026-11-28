## **Problem: Design a Thread-Safe LRU Cache**

Implement an LRU (Least Recently Used) Cache with a fixed capacity.

The cache should support the following operations:

1. `get(key)` – Return the value associated with the key. Return `-1` if the key does not exist.
2. `put(key, value)` – Insert or update a key-value pair. If capacity is exceeded, remove the least recently used entry.

Every `get` and `put` operation should update the usage order appropriately.

**Requirements:**

- Implement in Java.
- Ensure thread safety.
- Both `get` and `put` should have O(1) average time complexity.
- Handle invalid capacity and edge cases.