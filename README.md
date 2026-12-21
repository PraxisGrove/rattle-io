# rattle-io

Standard-library-style non-blocking I/O primitives for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

`rattle-io` separates raw Linux kernel system calls from Sans-I/O protocol state machines so higher-level protocol crates (`rattle-http`, `rattle-tls`, `rattle-websocket`, `rattle-postgres`) remain deterministic byte-buffer transformers.

## Modules

- **`rattle_io::buf::RingBuf`** — Contiguous-slice byte buffer with automatic in-place compaction for zero-allocation steady-state network reads/writes.
- **`rattle_io::slab::{Slab, Token}`** — Pre-allocated $O(1)$ generational slot table mapping 64-bit `epoll` user tokens to connection state while rejecting stale tokens.
- **`rattle_io::epoll::{Epoll, EpollEvent, Interest}`** — Safe wrapper over `std::os::linux::{epoll_create1, epoll_ctl_add, epoll_ctl_mod, epoll_ctl_del, epoll_wait}` using Linux `x86_64`'s packed 12-byte `epoll_event` ABI.
- **`rattle_io::clock`** — Monotonic and Unix millisecond/nanosecond clocks over `std::os::linux::clock_gettime` (16-byte `timespec` contract).
- **`rattle_io::rand`** — Cryptographically secure random byte filling via `std::os::linux::getrandom` with `EINTR` retry handling.
- **`rattle_io::dns`** — Sans-I/O RFC 1035 DNS `IN A` query encoder and bounded compression-pointer response decoder.

## Bazel Usage

In `MODULE.bazel`:

```python
bazel_dep(name = "rattle_io", version = "0.1.0")
git_override(
    module_name = "rattle_io",
    remote = "https://github.com/PraxisGrove/rattle-io.git",
    commit = "<COMMIT_SHA>",
)
```

In `BUILD.bazel`:

```python
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "app",
    deps = [
        "@rattle//library/std",
        "@rattle_io//:rattle_io",
    ],
)
```

## License

Apache-2.0
