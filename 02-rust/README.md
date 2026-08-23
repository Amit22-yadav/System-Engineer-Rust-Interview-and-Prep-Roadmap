# 02 — Rust

Already fluent in production Rust (Tokio, async/await, Rayon, lock-free structures — the matching
engine sustaining 728K orders/sec is real evidence of this). This folder is about closing the
specific gaps that show up in this category's interviews, not learning Rust from zero.

- [ ] **[The Rust Book](https://doc.rust-lang.org/book/)** — quick refresh pass on
      ownership/borrowing specifically. Cloudflare's own hiring guidance: not expert fluency
      required, just no hesitation here.
- [ ] **Tokio's async runtime internals** — how the scheduler actually works. Pull this in when a
      real question surfaces (from OSS work, from day-job debugging), not as cold study.
- [ ] **`unsafe` Rust patterns** — same approach: read when something at work or in an OSS PR
      actually requires reasoning about it.

## Where the evidence already exists

- The order-matching engine (price-time priority order book, criterion benchmarks, sustained
  728K orders/sec, peak 1M+) — strong material for the weekly system-design narration habit.
- The EROFS mount work (`erofs_mount.rs`, the mount-guard drop-order bug, the fingerprint/staleness
  fix) — real production Rust under real kernel constraints. This is the single best interview
  story available right now; see [08-interview-prep](../08-interview-prep/README.md) for how to use it.
