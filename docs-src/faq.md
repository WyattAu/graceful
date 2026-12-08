# Frequently asked questions

## Which platforms are supported?

Ctrl+C (SIGINT) is handled on all platforms; SIGTERM is additionally handled on Unix. That covers bare processes, systemd, Docker, and Kubernetes stop sequences.

## Does shutdown-kit require tokio?

The primitives are async and the documented examples use tokio. The broadcast/guard plumbing is runtime-agnostic, but first-class support and testing target tokio services.

## Is there unsafe code?

No — the crate carries `#![forbid(unsafe_code)]` at the crate root, and the crate denies missing documentation on every public item.

## Who uses it?

Seven repositories in the WyattAu estate consume shutdown-kit, including the estate-integration suite where it is exercised under CI on every change.

## Where is the API reference?

Every release is documented on [docs.rs/shutdown-kit](https://docs.rs/shutdown-kit). The source lives at [github.com/WyattAu/graceful](https://github.com/WyattAu/graceful).

## How is it licensed?

Dual-licensed MIT or Apache-2.0, at your option.
