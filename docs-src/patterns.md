# Shutdown patterns

## What is the coordinated shutdown sequence?

[`run_shutdown`] is the one-call version of the whole kit: it waits for the OS signal, drains in-flight work against a budget, then runs a finalize hook with the remaining time. Each stage has a typed failure mode, so a stalled deploy surfaces as `DrainTimeout` or `ShutdownTimeout` rather than a hang.

```rust,no_run
use shutdown_kit::{ShutdownConfig, ShutdownGuard, run_shutdown};

# async fn example() -> Result<(), shutdown_kit::ShutdownError> {
let guard = ShutdownGuard::new();
let task = guard.clone();
tokio::spawn(async move {
    let _ = task.wait_for_shutdown().await; // stop on signal
    // ... flush buffers, close connections ...
    drop(task);                             // drain contribution done
});

run_shutdown(ShutdownConfig::defaults(), &guard, || async {
    tracing::info!("final flush complete");
    Ok(())
}).await?;
# Ok(())
# }
```

## How do tasks observe shutdown?

Two equivalent styles exist on [`ShutdownGuard`]:

- Poll `guard.is_shutdown()` in a loop (simple for tick-style workers).
- Await `guard.wait_for_shutdown()` (event-driven; the guard also implements the future directly).

Guard clones are cheap; hand one to every spawned task and drop it when the task finishes its shutdown contribution. The sequence completes when all clones are dropped or the drain budget expires.

## How do non-task components listen?

Anything outside the guard system can subscribe to the broadcast channel with [`subscribe_shutdown`] or trigger a shutdown programmatically with [`trigger_shutdown`] — useful for health-check endpoints that accept a "drain now" request, or for tests.

## When should I trigger shutdown manually?

Tests (deterministic startup/stop cycles), admin endpoints ("drain now"), and supervisor handoffs — anywhere the OS signal is not the source of truth.

[`run_shutdown`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/fn.run_shutdown.html
[`ShutdownGuard`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/struct.ShutdownGuard.html
[`subscribe_shutdown`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/fn.subscribe_shutdown.html
[`trigger_shutdown`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/fn.trigger_shutdown.html
