# Configuration

## What does ShutdownConfig control?

[`ShutdownConfig`] carries the two stage budgets of the coordinated sequence:

- `drain_timeout`: how long in-flight work may keep running after the signal (guard clones dropping = drain contribution done).
- `shutdown_timeout`: the overall budget; the finalize hook gets whatever remains after draining.

`ShutdownConfig::defaults()` provides production-sensible values out of the box.

## How do failures surface?

The sequence never hangs silently: [`ShutdownError`] is the single typed error with three variants.

| Error | Meaning | Typical fix |
|---|---|---|
| `DrainTimeout` | a guard clone stayed alive past `drain_timeout` | shorten the task's stop path, or raise the drain budget |
| `ShutdownTimeout` | the finalize hook exceeded the remaining overall budget | move slow flushes into the drain phase, or raise the total |
| `TaskFailed` | the finalize hook returned an error | fix the hook; the error is passed through unchanged |

## Does the kit panic on misconfiguration?

No. The crate is `#![forbid(unsafe_code)]` and error-driven: every timeout path returns the typed variant naming the stage, so the failure shows up in service logs with a clear owner.

[`ShutdownConfig`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/struct.ShutdownConfig.html
[`ShutdownError`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/enum.ShutdownError.html
