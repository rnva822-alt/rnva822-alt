![rnva822-alt · Backend systems and developer tools](assets/cover.svg)

I build backend services and tools for tracking down slow requests, build regressions and missing work. Each project below has a small example you can inspect.

### What happens if a worker comes back too late?

**[ShiftQueue](https://github.com/rnva822-alt/shiftqueue)** · Go + PostgreSQL

A worker takes a job and stops responding. Another worker picks it up. When the first one returns, both have a result. Which write should the database accept?

[Replay a real worker crash](https://rnva822-alt.github.io/shiftqueue/) · [Try a stale write](https://github.com/rnva822-alt/shiftqueue#try-a-stale-write) · [Read the locking strategy](https://github.com/rnva822-alt/shiftqueue/blob/main/docs/architecture.md) · [See the console](https://github.com/rnva822-alt/shiftqueue/blob/main/docs/console.png)

### Five more problems to explore

| Project | What to look for | Try it |
| :--- | :--- | :--- |
| **[TraceDiff](https://github.com/rnva822-alt/tracediff)** · TypeScript | Why did the shipping quote take an extra 620 ms? | [Compare traces ↗](https://rnva822-alt.github.io/tracediff/) |
| **[SeatLock](https://github.com/rnva822-alt/seatlock)** · C# | Twenty people race for one seat. The winner loses the response. | [Watch the replay ↗](https://github.com/rnva822-alt/seatlock/blob/main/docs/race.webp) |
| **[BuildScope](https://github.com/rnva822-alt/buildscope)** · C++ | How much of a 4.4 s build regression was idle time? | [Inspect the build ↗](https://rnva822-alt.github.io/buildscope/) |
| **[RetryLab](https://github.com/rnva822-alt/retrylab)** · Java | Why did the policy with the lowest p95 give up on 336 clients? | [Replay the outage ↗](https://rnva822-alt.github.io/retrylab/) |
| **[StockLens](https://github.com/rnva822-alt/stocklens)** · Python | The shop shows 102 notebooks. The warehouse counts 84. | [Trace the count ↗](https://rnva822-alt.github.io/stocklens/) |
