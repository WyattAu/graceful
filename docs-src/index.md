# shutdown-kit documentation

 shutdown-kit (crate `graceful`) is a graceful-shutdown kit for Rust services: OS signal handling, RAII shutdown guards, configurable drain budgets, and a coordinated shutdown sequence — with `#![forbid(unsafe_code)]`.

## What it solves

Stopping a network service safely requires four things that are easy to get subtly wrong: catching the right signals on every platform, telling every background task to stop, waiting a bounded time for in-flight work to drain, and running final cleanup with a budget. shutdown-kit packages those as one coordinated sequence so a service can be killed with SIGTERM and exit cleanly, every time.

## Where to start

- [Quickstart](/docs/quickstart.html): install the crate and wire a minimal tokio service in under twenty lines.
- [Shutdown patterns](/docs/patterns.html): the coordinated `run_shutdown` sequence, RAII guards, and broadcast subscribers.
- [Configuration](/docs/configuration.html): drain and shutdown budgets, and the three typed failure modes.
- [FAQ](/docs/faq.html): platform coverage, runtime requirements, and unsafe policy.

## Install

```sh
cargo add shutdown-kit
```

The current release is 0.3.3. API reference for every release is on [docs.rs/shutdown-kit](https://docs.rs/shutdown-kit); source is on [GitHub](https://github.com/WyattAu/graceful).
