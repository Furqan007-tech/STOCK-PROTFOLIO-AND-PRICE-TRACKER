# 📈 Stock Portfolio and Price Tracker

A console-based Java application for tracking stock prices and managing a
simulated portfolio, built as a Data Structures and Algorithms course project (DSA Project 19).

Every core feature is powered by a hand-built data structure or algorithm
(no `PriorityQueue`, no `Collections.sort`), and each one is benchmarked
against its brute-force alternative.

> ⚠️ Educational only. No real trading and no live market data.

## ✨ Features
- **Portfolio management:** buy and sell, with average-cost profit/loss tracking
- **Undo:** reverse the last trade, restoring the exact previous state (stack)
- **Price analytics:**
  - Moving average in O(n) using a running sum
  - Rolling high using a monotonic deque in O(n)
  - Min/max between any two days using a segment tree in O(log n)
  - Top gainers and losers using a size-k min-heap in O(n log k)
  - Best buy/sell finder using dynamic programming in O(n)
- **Trade history:** sortable using a custom merge sort
- **Persistence:** save and load prices and trades as CSV
- **Benchmark mode:** compares brute force with optimized versions on large generated data
- **Automated tests:** `TestRunner` checks each optimized algorithm against its brute-force twin

## 🚀 Getting Started
Requires JDK 11+ (tested on 21).

```bash
javac -d out src/*.java
java -cp out Main          # run the app
java -cp out TestRunner    # run the tests
```

## 🧠 Data Structures Used
| Structure | Class | Used for | Cost |
|---|---|---|---|
| Dynamic array | `PriceSeries` | Daily prices per stock | O(1) append / get |
| Deque | `MaxDeque` | Rolling high | O(n) total |
| Heap | `MinHeap` | Top-k movers | O(n log k) |
| Stack | `UndoStack` | Undo last trade | O(1) push/pop |
| Segment tree | `SegmentTree` | Range min/max | O(log n) query |

## 👥 Team
- **Furqan Gul Hashmi:** PriceSeries, MaxDeque, SegmentTree, moving average
- **Younas Khan:** MinHeap, TopMovers, MySort, best-trade DP
- **Sadaaqat Ali Khan:** Portfolio, Trade, Holding, UndoStack, CsvStore, Market, Main, TestRunner
- **Shared:** Benchmark
