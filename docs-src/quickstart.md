# Quickstart

## How do I install shutdown-kit?

```sh
cargo add shutdown-kit
```

The crate is `shutdown-kit` (repository: `graceful`). It integrates with tokio-based services; the examples below assume `tokio` with the `macros` and `rt-multi-thread` features.

## What is the minimal wiring?

A service needs three pieces: a [`ShutdownGuard`] cloned into every background task, the [`shutdown_signal`] future handed to the server, and a drop of the root guard after the server returns.

```rust,no_run
use shutdown_kit::{ShutdownGuard, shutdown_signal};

#[tokio::main]
async fn main() {
    let guard = ShutdownGuard::new();

    // Background tasks observe shutdown through their own guard clone.
    let g = guard.clone();
    tokio::spawn(async move {
        loop {
            if g.is_shutdown() {
                break; // stop cleanly
            }
            tokio::time::sleep(std::time::Duration::from_secs(1)).await;
        }
    });

    // The server stops when the OS signal arrives.
    let app = axum::Router::new();
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();

    tokio::select! {
        result = axum::serve(listener, app).with_graceful_shutdown(shutdown_signal()) => {
            if let Err(e) = result { eprintln!("server error: {e}"); }
        }
        _ = shutdown_signal() => {}
    }

    // Dropping the root guard signals all task clones to stop.
    drop(guard);
}
```

## Which signals are handled?

Ctrl+C (SIGINT) on all platforms, plus SIGTERM on Unix — the two signals container runtimes and process managers send on stop.

[`ShutdownGuard`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/struct.ShutdownGuard.html
[`shutdown_signal`]: https://docs.rs/shutdown-kit/latest/shutdown_kit/fn.shutdown_signal.html
