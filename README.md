![rnva822-alt · Backend systems and developer tools](assets/cover.svg)

### [ShiftQueue](https://github.com/rnva822-alt/shiftqueue) &nbsp;·&nbsp; Go + PostgreSQL

**A worker disappears halfway through a job. Can another worker safely finish it?** In the recorded run, the second worker takes over with a new fencing token. If the first worker comes back, PostgreSQL rejects its stale result.

[Replay the crash ↗](https://rnva822-alt.github.io/shiftqueue/) &nbsp;·&nbsp; [Try a stale write](https://github.com/rnva822-alt/shiftqueue#try-a-stale-write) &nbsp;·&nbsp; [Read the locking strategy](https://github.com/rnva822-alt/shiftqueue/blob/main/docs/architecture.md) &nbsp;·&nbsp; [Diagnose a stalled queue](https://github.com/rnva822-alt/shiftqueue#diagnose-a-stalled-queue)

### Systems labs

**[QuorumTrail](https://github.com/rnva822-alt/quorumtrail) · Go + WebAssembly**

[Split a five-node Raft cluster](https://rnva822-alt.github.io/quorumtrail/) and give two leaders different values for the same key. Watch which entry survives, then edit the failure sequence and run it again. [How the voters repair their logs](https://github.com/rnva822-alt/quorumtrail/blob/main/docs/architecture.md)

**[Spillframe](https://github.com/rnva822-alt/spillframe) · C++20**

[Follow a SQL query through nine runs](https://rnva822-alt.github.io/spillframe/). Changing the sort buffer and merge width cut the number of merge passes from nine to two on the same 25,000 orders. [Inside the query engine](https://github.com/rnva822-alt/spillframe/blob/main/docs/architecture.md)

### Five more engineering problems

| Project | Try the example | Inside the code |
| :--- | :--- | :--- |
| **[Riverfold](https://github.com/rnva822-alt/riverfold)** · Rust | [Restart a stream](https://rnva822-alt.github.io/riverfold/) and follow a duplicate event through a SQLite checkpoint. | [Checkpoint audit](https://github.com/rnva822-alt/riverfold/blob/main/src/audit.rs) |
| **[MergeBoard](https://github.com/rnva822-alt/mergeboard)** · TypeScript | [Merge two offline boards](https://rnva822-alt.github.io/mergeboard/). Both editors renamed the same card. | [Conflict resolution](https://github.com/rnva822-alt/mergeboard/blob/main/src/crdt.ts) |
| **[SeatLock](https://github.com/rnva822-alt/seatlock)** · C# | [Inspect 20 buyers’ receipts](https://rnva822-alt.github.io/seatlock/) for a single seat, then compare the retry. | [SQLite transaction](https://github.com/rnva822-alt/seatlock/blob/main/src/SeatLock/BookingStore.cs) |
| **[BuildScope](https://github.com/rnva822-alt/buildscope)** · C++ | [Compare two builds](https://rnva822-alt.github.io/buildscope/). How much of a 4.4 s slowdown came from idle time? | [Interval sweep](https://github.com/rnva822-alt/buildscope/blob/main/src/analysis.cpp) |
| **[RetryLab](https://github.com/rnva822-alt/retrylab)** · Java | [Replay an outage](https://rnva822-alt.github.io/retrylab/). The policy with the fastest p95 lost 336 clients. | [Multi-run simulation](https://github.com/rnva822-alt/retrylab/blob/main/src/main/java/dev/retrylab/Sweep.java) |

### Tools for everyday debugging

- **[TraceDiff](https://github.com/rnva822-alt/tracediff)** · [Compare two HAR files](https://rnva822-alt.github.io/tracediff/) in the browser and export a performance budget report without sharing request URLs.
- **[StockLens](https://github.com/rnva822-alt/stocklens)** · [Trace an inventory mismatch](https://rnva822-alt.github.io/stocklens/) from 102 notebooks on the storefront to 84 in the warehouse.
