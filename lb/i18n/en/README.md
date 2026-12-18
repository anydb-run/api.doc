# lb

A pure MoonBit load-balancing and exponential backoff algorithm library with zero external dependencies, supporting Native, Wasm-GC, Wasm, and JS targets.

Extracts smooth weighted round-robin, uniform and weighted random shuffle, and truncated exponential backoff with jitter. No coupling to system clock or random source, enabling deterministic unit tests and cross-platform reuse.

## Usage Example

Import it in `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configure the exponential backoff and smooth weighted round-robin scheduler:

```moonbit
// Compute the delay for the `attempt`-th reconnection, capped at the limit with jitter applied
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Create a smooth weighted round-robin scheduler from weights
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Compute the failover order for the candidate node slice in place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithms and Features

- `Swrr` takes a constant-time cursor round-robin fast path when all node weights are equal; otherwise it maintains smooth distribution to avoid consecutive bursts on high-weight nodes
- `Swrr::order_subset`, `uniform_shuffle`, and `weighted_shuffle` all support in-place reordering within an index range, with zero extra slice allocation
- `Backoff::delay_ms` uses bit operations to cap the limit and `Int64` arithmetic to prevent shift overflow, supporting `None`, `Full`, and `Equal` jitter

## Interface Overview

### Truncated Exponential Backoff

- `Jitter`: Jitter mode enumeration (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: construct a configuration and compute backoff delay in milliseconds

### Smooth Weighted Round-Robin and Shuffling

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Construct and reset the scheduling state
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: pick the next node or determine a priority ordering for the candidate slice
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: uniform and weighted shuffle without replacement

### Error Types

- `LbError`: Includes `InvalidBackoff` and `InvalidWeights`, and provides a `message()` method

See [lb](https://github.com/anydb-run/api/tree/main/lb) for source code and tests.
