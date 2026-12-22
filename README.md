# Order matching engine

A small limit order book and matching engine in C++20, with price-time priority and a thread-safe event queue.

## How it works

```mermaid
flowchart LR
    P1[Producer thread] --> Q[Thread-safe queue]
    P2[Producer thread] --> Q
    Q --> E[Engine thread] --> B[Order book] --> T[Trade log]
```

- **Many producers, one matcher.** Any thread can submit orders and cancels. One worker thread owns the book, so the matching code needs no locks.
- **Price-time priority.** Best price first, then first in, first out within a price level.
- **Partial fills and cancels** are supported.
- **Integer prices** in ticks, such as cents, so there is no floating-point rounding.
- `stop()` finishes every queued event before the worker exits.

### Design notes

- Trades execute at the ask price, which keeps results deterministic.
- A cancel searches the book for the order, so it takes linear time. An index from order ID to position would make it faster.
- An engine runs once: create a new one instead of restarting it.

## Build and test

Needs CMake 3.16 or newer and a C++20 compiler. GoogleTest is downloaded during the build.

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
./build/order_matching_engine
```

## Layout

| Path | Contents |
| --- | --- |
| `include/ome` | Public headers |
| `src` | Order book, engine and a demo program |
| `tests` | Unit tests for the book and the engine |
