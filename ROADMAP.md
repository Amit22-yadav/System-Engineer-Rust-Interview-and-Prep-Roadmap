# Roadmap — Systems Engineer, Rust

12-month prep plan for the pivot out of blockchain/backend into Rust systems / infrastructure
engineering — the container-runtime, kernel-adjacent, edge-networking category. Started 23 Aug
2026 — job search opens once this closes out, ~Aug 2027.

This is the phased plan. For *who's hiring* see [07-target-companies](07-target-companies/README.md);
for *how they interview* see [08-interview-prep](08-interview-prep/README.md); every reading item
below links out to its full topic folder.

---

## Standing habits — run every week/quarter, underneath every phase

- **Weekly design narration.** Narrate one system's design out loud or in writing: bottlenecks,
  failure modes, what changes with more time. Alternate your own systems (EROFS mount, the
  matching engine, PolyBFT quorum/replication) with prompts drawn from target companies (a global
  edge cache, a container runtime, a hypervisor's memory-isolation model).
- **Weekly reading — Cloudflare engineering blog.** Pingora, QUIC, DDoS mitigation, Workers
  architecture posts. Explicitly what companies in this space expect candidates to have already read.
- **Quarterly market check-in.** 30 minutes, once per phase: re-search target companies' open
  roles plus `"Rust" "systems engineer"` / `"Rust" "infrastructure engineer"` on LinkedIn, note
  anything new that keeps showing up in requirements, adjust the plan. See
  [07-target-companies](07-target-companies/README.md) for search strings.

---

## Verdict — system design course

Skip it. Buy **Designing Data-Intensive Applications** (Kleppmann) instead — the one real
purchase. Details in [06-distributed-systems-and-system-design](06-distributed-systems-and-system-design/README.md).

---

## Phase 01 — Kernel, filesystem & Rust foundation
**Months 1–3 · Aug – Nov 2026**

- [ ] **Reframe the resume.** Lead with "Distributed Systems & Infra Engineer," not "Blockchain &
      Backend Engineer." Recast the PolyBFT quorum, slashing, and P2P-discovery lines in
      consensus/replication language. See [08-interview-prep](08-interview-prep/README.md).
- [ ] **OSTEP — Persistence part.** File system implementation, FFS, crash consistency/journaling,
      log-structured FS. Maps directly onto the EROFS/OverlayFS work already shipping.
- [ ] **OSTEP — Address spaces & paging.**
- [ ] **`man 7 namespaces`, `man 7 cgroups`** + hands-on `unshare`/`nsenter`/`cgcreate`.
- [ ] **Kernel docs — overlayfs.rst, EROFS.**
- [ ] **Nydus / Dragonfly source** (`dragonflyoss/nydus`).
- [ ] **The Rust Book — ownership/borrowing refresh.**
- [ ] **Practice explaining container vs VM cold**, out loud, under 2 minutes.
- [ ] **DDIA — Part I, Foundations of Data Systems.**

Full resource list: [01-operating-systems-and-linux](01-operating-systems-and-linux/README.md),
[02-rust](02-rust/README.md).

---

## Phase 02 — Networking depth & Kubernetes
**Months 4–6 · Nov 2026 – Feb 2027**

The single biggest gap between where things stand today and what this category's interviews test.

- [ ] **TCP congestion control** — Reno, Cubic, BBR.
- [ ] **TLS 1.3 handshake + 0-RTT tradeoffs** — practice drawing it from memory.
- [ ] **HTTP/2 multiplexing vs HTTP/3 QUIC.**
- [ ] **DNS resolution path, DoH/DoT.**
- [ ] **Anycast routing, BGP path-selection basics.**
- [ ] **Implement a rate limiter** — fixed window, sliding window, token bucket.
- [ ] **Implement a connection pool** — fairness, timeout, exhaustion behavior.
- [ ] **Read *High Performance Browser Networking*.**
- [ ] **Skim RFC 8446 (TLS 1.3).**
- [ ] **Kubernetes hands-on** — `kind`/`minikube`, write a small CRD/operator.
- [ ] **DDIA — Part II, Distributed Data.**
- [ ] **First OSS PR** — `containerd`/`runc`/`nydus` or the `rustls`/`quinn` orbit.

Full resource list: [03-networking](03-networking/README.md), [05-kubernetes](05-kubernetes/README.md).

---

## Phase 03 — Virtualization depth & public proof
**Months 7–9 · Feb – May 2027**

- [ ] **QEMU/KVM fundamentals.**
- [ ] **RustVMM source and docs.**
- [ ] **Ceph and OVN/OVS basics.**
- [ ] **DDIA — Part III, Derived Data.**
- [ ] **Write up the EROFS work** once cleared to share — the ELOOP/EINVAL kernel gotchas, the
      mount-guard drop-order bug.
- [ ] **Second OSS contribution, larger scope.**
- [ ] **Deepen Rust internals as gaps surface** — tokio scheduler, unsafe Rust patterns.
- [ ] **Two flavors of informal mock interview** — one Linux/written-style, one networking-deep-dive-style.

Full resource list: [04-containers-and-virtualization](04-containers-and-virtualization/README.md).

---

## Phase 04 — Job-hunt prep
**Months 10–12 · May – Aug 2027**

- [ ] **Finalize the resume as "Systems Engineer, Rust,"** not "Backend Developer."
- [ ] **Formal mock interviews, company-specific** — full 5-stage loops, timed, with feedback.
- [ ] **DSA refresh weighted correctly** — parsing, state machines, streams, rate-limiting
      patterns. Secondary to the design/networking rounds, not the main event.
- [ ] **Apply** — see [07-target-companies](07-target-companies/README.md) for the live list.
- [ ] **Begin outreach.**

Full detail: [08-interview-prep](08-interview-prep/README.md).

---

*Working plan, not a contract. The two habits worth protecting above everything else: weekly
design narration, and reading Cloudflare's engineering blog every week.*
