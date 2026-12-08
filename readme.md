# Toy Order Matching Engine (C++)

A single-threaded, price–time priority order matching engine written in modern C++. Built as an educational system to explore order book data structures, matching invariants, determinism, and low-latency design trade-offs.

---

## Features

- **Price–time priority matching:** Best price first, with strict first-in, first-out (FIFO) ordering within each price level.
- **Immediate matching:** Incoming orders match on placement against resting liquidity.
- **Partial and full fills:** Handles both complete executions and remaining unfilled quantities.
- **Order cancellation:** Supports canceling resting orders by order ID.
- **Top-of-book queries:** Fast access to the best bid and best ask.
- **Modular separation:** Decouples matching semantics, order book state, and underlying data structures.

---

## Architecture & Data Structures

Each side of the book (`BUY` and `SELL`) combines three structures:

- **`std::map<Price, LinkedList<Order>>`**
  - Keeps price levels sorted.
  - Provides direct access to the best bid and best ask via `begin()` and `--end()` (note: `std::map` access/insertion/erasure is logarithmic in the number of price levels, while top-of-book iterators give direct access to the extreme price level).
- **`LinkedList<Order>`**
  - Preserves arrival order (FIFO) at a given price level.
  - Supports O(1) push/pop and node removal when the node handle is known.
- **`std::unordered_map<OrderId, Node*>`**
  - Maps each active order ID to its list node for O(1) lookup and cancellation without scanning price levels.

### Key Invariants

- **No empty/stale price levels:** Price levels are removed when their order queue becomes empty so best bid/ask pointers always reflect live liquidity.
- **Deterministic execution:** Strict price–time ordering ensures reproducible fills for a given input stream.
- **Live quantity only:** Cancellations remove only unexecuted remaining quantity; already-filled portions are untouched.

---

## Matching Rules

1. **Immediate evaluation:** A new order attempts to match as soon as it arrives.
2. **Price crossing:**
   - A `BUY` order matches against resting `SELL` orders at prices less than or equal to the buy price, starting from the lowest sell price.
   - A `SELL` order matches against resting `BUY` orders at prices greater than or equal to the sell price, starting from the highest buy price.
3. **Termination & resting:** Matching stops when the incoming order is completely filled or no compatible opposing price levels remain. Any unfilled quantity is appended to the appropriate side of the book.

---

## Threading Model

The matching engine runs on a **single thread** by design:

- Strict price–time serialization avoids race conditions and ambiguous event ordering.
- Deterministic replay is straightforward when state transitions are sequential.
- Avoiding locks on the hot matching path keeps latency predictable and design complexity low.

In production architectures, concurrency typically sits outside the matching core—handling network I/O, message decoding, persistence, and pre-trade risk checks.

---

## Build & Run

### Compile

```bash
g++ -std=c++17 -O2 main.cpp orderMatching.cpp -o matcher
