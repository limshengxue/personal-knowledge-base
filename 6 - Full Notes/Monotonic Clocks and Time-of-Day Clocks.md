2026-12-29

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Monotonic Clocks and Time-of-Day Clocks

## Core Idea

Computers expose different clocks because answering "What time is it?" is fundamentally different from answering "How much time has elapsed?"

- **Time-of-day clock (wall clock):** estimates the current calendar time, typically represented as a Unix timestamp. Used for recording when an event occurred.
- **Monotonic clock:** measures elapsed time relative to an arbitrary reference point. It never moves backwards within its clock domain, although successive readings may be equal.

Think of the wall clock as a calendar and the monotonic clock as a stopwatch.

## Comparison

| Property | Time-of-day clock | Monotonic clock |
| --- | --- | --- |
| Meaning | Current date and time | Elapsed time relative to a local reference |
| Epoch | Common convention (e.g. Unix epoch, 1970-01-01 UTC) | Implementation-dependent reference |
| Can move backwards? | Yes, if corrected backwards | No, within the same clock domain |
| Clock synchronization | Commonly synchronized using NTP | Not synchronized to a common global epoch |
| Compare readings between machines? | Approximate comparison possible; clock uncertainty matters | Generally no |
| Measure durations? | Unsafe if the clock changes | Preferred for local elapsed durations |
| Persist a raw reading across reboot? | Useful as a calendar timestamp | Not generally meaningful |
| Python | `time.time()` or `datetime.now(timezone.utc)` | `time.monotonic()` or `time.perf_counter()` for performance measurement |
| Linux | `CLOCK_REALTIME` | `CLOCK_MONOTONIC` |

## Why a Wall Clock Can Be Wrong

Physical oscillators do not tick at exactly the same rate. Two machines can have a clock offset (difference in indicated time) and clock drift (accumulating error caused by rate differences).

Network Time Protocol (NTP) estimates the difference between a local clock and time sources. Synchronization is limited by the uncertainty of network delays and local hardware.

Clock correction can be performed by:
- **Stepping:** immediately changing the indicated time, potentially moving it backwards.
- **Slewing:** gradually changing the rate at which the clock advances to reduce the offset.

Manual clock corrections, VM clock events, and leap-second handling may also affect the wall clock. UTC timestamps avoid timezone and daylight-saving conversion ambiguities, but they do not remove physical clock error.

### Example: Wall Clock Jump During a Request

Suppose a request actually takes 3 seconds, but NTP or an administrator steps the system clock backwards by 5 seconds while it is running.

| Event | Wall-clock reading | Monotonic reading |
| --- | --- | --- |
| Start | 12:00:00 | 100 s |
| One second later | 12:00:01 | 101 s |
| Clock stepped backwards by 5 seconds | 11:59:56 | 101 s |
| End (two more seconds later) | 11:59:58 | 103 s |

- Wall-clock duration = -2 seconds (incorrect).
- Monotonic duration = 3 seconds (correct in this illustrative example).

```mermaid
sequenceDiagram
    participant W as Wall clock
    participant M as Monotonic clock
    Note over W,M: Start: 12:00:00 / 100s
    Note over W,M: One second passes
    Note over W: 12:00:01
    Note over M: 101s
    Note over W: Clock correction to 11:59:56
    Note over M: Unchanged by clock step
    Note over W,M: Two more seconds pass
    Note over W: End: 11:59:58 (-2s)
    Note over M: End: 103s (+3s)
```

A forward jump can cause the opposite problem: a timeout may appear to expire prematurely.

## How Monotonic Clocks Work

The operating system exposes a non-decreasing clock, normally derived from hardware timing facilities. The application uses the difference between two readings, rather than interpreting either reading as a calendar timestamp.

```python
import time

started = time.monotonic()

# Perform work
time.sleep(0.1)

elapsed = time.monotonic() - started
print(f"Elapsed: {elapsed:.3f}s")
```

For a local operation with a five-second timeout:

```python
import time

deadline = time.monotonic() + 5.0

def remaining_timeout() -> float:
    return max(0.0, deadline - time.monotonic())
```

Pass the remaining budget to each blocking call rather than giving each retry the original full timeout. Checking the deadline does not interrupt a blocked operation by itself; the call or runtime must enforce that timeout.

Use a wall clock for event timestamps:

```python
from datetime import datetime, timezone

created_at = datetime.now(timezone.utc)
```

Applications often need both values: a UTC timestamp for logs and a monotonic duration for latency metrics.

## Monotonic Does Not Mean Perfect

- Non-decreasing does not guarantee that every invocation returns a distinct value.
- Clock resolution (smallest distinguishable increment) is different from accuracy (closeness to true time).
- The clock may run faster or slower than real elapsed time; monotonicity alone does not bound drift.
- On Linux, `CLOCK_MONOTONIC` is protected from wall-clock steps but can be gradually rate-adjusted; `CLOCK_MONOTONIC_RAW` excludes those frequency corrections.
- Linux `CLOCK_MONOTONIC` excludes time spent in system suspend. `CLOCK_BOOTTIME` includes system suspend. Other operating systems may behave differently, so choose a clock according to whether the deadline must include suspend.
- Ordinary process sleep, scheduling delays, or GC pauses while the system continues running are different from suspending the entire system.
- A monotonic reading is not necessarily process-local: processes on the same host may share a clock domain. Do not assume this makes readings comparable across hosts, reboots or arbitrary clock domains.

## Why Distributed Systems Cannot Rely on Physical Clocks for Ordering

Suppose:
- Machine A records event A at 12:00:01.
- Machine B records event B at 12:00:00.
- B's physical clock is two seconds behind A's.

Event B could actually have occurred after event A. Even synchronized wall clocks have residual uncertainty, so smaller wall-clock timestamps are not proof of causal precedence.

Monotonic clocks solve local elapsed-time measurement, not this cross-machine ordering problem. Different hosts may have different reference points and clock rates.

For distributed ordering, consider:
- Lamport logical clocks: represent an order consistent with happens-before relationships, but cannot by themselves distinguish concurrency.
- [[Version Vectors]]: track causal history and detect concurrent versions.
- Consensus-backed sequence numbers or ownership epochs: establish a protocol-defined order where required.

Physical timestamps are useful for approximate cross-machine log correlation, but correctness-critical ordering should use a protocol that accounts for uncertainty or explicitly establishes order.

## Relationship to Leases and Fencing Tokens

A lease coordinator can use a suitable local monotonic clock to measure its lease duration, avoiding premature or delayed expiry due to wall-clock steps. Lease protocols still need explicit handling of clock-rate assumptions, suspension, process recovery and coordinator failover.

Monotonic clocks cannot prevent a worker from pausing after checking a lease or prevent an in-flight message from arriving late. Therefore a correct local timeout is not proof of valid distributed ownership.

Example:
1. Worker A gets lease epoch 41.
2. Worker A pauses.
3. The lease expires and Worker B acquires epoch 42.
4. Worker B publishes with token 42.
5. Worker A resumes and attempts a write with token 41.
6. Storage rejects the stale generation.

See [[Zombie Processes and Fencing Tokens]]. A fencing token is an ordered ownership generation, not a monotonic clock reading.

## Selecting the Correct Clock

| Scenario | Recommended approach |
| --- | --- |
| Audit logs and created_at | UTC wall-clock timestamp |
| Run a job at 09:00 every Monday | Calendar schedule with timezone |
| API latency and benchmarking | Monotonic performance counter |
| Local retry timeout / backoff | Monotonic elapsed-time deadline |
| In-memory TTL, such as cache expiry | Monotonic deadline if relative duration is intended; choose suspend semantics |
| Durable expiration across reboot | Persist meaningful expiry data; define clock and recovery assumptions |
| Order changes across replicas | Causal metadata, sequence numbers or a coordination protocol |
| Reject former leaders or stale job owners | Fencing tokens validated at the resource |

> Use wall time to describe when; use monotonic time to measure how long; use a distributed protocol to establish correctness across machines.

# References

- Designing Data-Intensive Applications, 1st edition, Chapter 8: The Trouble with Distributed Systems (Unreliable Clocks).
- [Python time module documentation](https://docs.python.org/3/library/time.html)
- [Linux clock_gettime manual](https://man7.org/linux/man-pages/man2/clock_settime.2.html)
- ChatGPT technical discussion, 2026-12-29.
