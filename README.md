# Systems Engineer (Rust) — Interview & Prep Roadmap

A personal reference repo, modeled after [aasthas2022/SDE-Interview-and-Prep-Roadmap](https://github.com/aasthas2022/SDE-Interview-and-Prep-Roadmap), for the pivot out of blockchain and into
Rust systems / infrastructure engineering — the container-runtime, kernel-adjacent, edge-networking
space that companies like **Cloudflare** and **Canonical** hire for, and the same space the
TinkerBlox/UltraEdge work already sits in.

This isn't a generalist SDE prep repo. Every folder here is scoped to what actually shows up in
this category's interviews and job postings, sourced from real current listings and real
published interview-process reports — not guesswork.

## Start here

- **[ROADMAP.md](ROADMAP.md)** — the phased, 12-month plan. If you only read one file, read this one.

## Topics

| # | Topic | What it covers |
|---|-------|-----------------|
| 01 | [Operating Systems & Linux](01-operating-systems-and-linux/README.md) | OS fundamentals, Linux internals, namespaces/cgroups, kernel docs |
| 02 | [Rust](02-rust/README.md) | Ownership/borrowing, async runtime internals, unsafe patterns |
| 03 | [Networking](03-networking/README.md) | TCP/TLS/HTTP/DNS/BGP — the Cloudflare-interview gate |
| 04 | [Containers & Virtualization](04-containers-and-virtualization/README.md) | OCI/containerd/runc, LXC/LXD, QEMU/KVM, RustVMM |
| 05 | [Kubernetes](05-kubernetes/README.md) | CRDs, Operators, CNI/CSI — the recurring gap across postings |
| 06 | [Distributed Systems & System Design](06-distributed-systems-and-system-design/README.md) | DDIA, consensus, the weekly design-narration habit |
| 07 | [Target Companies](07-target-companies/README.md) | Who's hiring for this, with sources |
| 08 | [Interview Prep](08-interview-prep/README.md) | Company-specific interview processes, resume notes, mock-interview plan |

## Standing habits (not folder-specific — run every week)

- **Weekly system-design narration** — narrate one system's design out loud or in writing:
  bottlenecks, failure modes, what changes with more time. Alternate your own systems (EROFS
  mount, the matching engine, PolyBFT quorum/replication) with target-company-shaped prompts.
- **Weekly reading** — Cloudflare's engineering blog (Pingora, QUIC, DDoS, Workers).
- **Quarterly market check-in** — re-search target companies' open roles plus
  `"Rust" "systems engineer"` / `"Rust" "infrastructure engineer"` on LinkedIn. Catches a skill
  gap in month 2 instead of month 12.

## Verdict — paid courses

Skip a generic system-design interview course (Educative/Grokking-style — built for generalist
CRUD interviews). Buy **Designing Data-Intensive Applications** (Kleppmann) instead — see
[06-distributed-systems-and-system-design](06-distributed-systems-and-system-design/README.md).
