# Pattern adoption

Graceful shutdown for Rust services: signal handling, connection
draining, axum integration.

| Pattern | Status | Evidence |
|---|---|---|
| P62 | adopted | src/lib.rs:94 (drain timeout wired into ShutdownConfig; signal source in src/signal.rs, guard in src/guard.rs) |
| P64 | adopted | tests/proptest.rs:10 (proptest over drain and shutdown timing races) |
