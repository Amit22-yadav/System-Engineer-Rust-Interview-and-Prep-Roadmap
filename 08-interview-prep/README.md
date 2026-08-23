# 08 — Interview Prep

## Resume reframe (do this early, costs nothing)

- [ ] Lead with **"Distributed Systems & Infra Engineer,"** not "Blockchain & Backend Engineer."
- [ ] Recast the PolyBFT quorum, slashing, and P2P-discovery lines in consensus/replication
      language — drop the token-economy framing. The mechanism is the same work an etcd or Raft
      team would recognize.
- [ ] Finalize the title as **"Systems Engineer, Rust"** ahead of actually applying.

## Canonical — 2–3 months, written-heavy, fully async/remote culture

1. Take-home written background essay (high school → present) + psychometric assessment
2. Python assessment + Python technical interview
3. Linux technical interview — kernel/shell internals, file permission debugging, how SSH works,
   container-vs-VM explained cold
4. Cloud Platforms / Kubernetes technical discussion
5. Talent/behavioral round(s)

Canonical is remote-first — **writing quality is itself being evaluated at every stage**, not just
the essay. Draft written answers, don't just think through them.

## Cloudflare — ~5 stages, networking is the real gate

1. Recruiter screen (30 min)
2. Technical phone screen (60 min) — one medium/hard coding problem, Rust/Go/TypeScript
3. Optional take-home (~4h), systems-focused
4. Onsite (4–5 rounds): 2 coding rounds (DS + applied systems), a **networking deep-dive**, system
   design, hiring-manager/values, behavioral

Rust expertise isn't required — just no fear of ownership/borrowing. The TLS/QUIC questions can't
be bluffed; the networking round is the stated differentiator between strong and weak candidates.

## DSA — weighted correctly, not skipped

Cloudflare's own stated emphasis: parsing, state machines, streams, rate-limiting patterns, done in
Rust or Go — not generic LeetCode grinding, and not Python. Secondary to the design and networking
rounds for this role class, not the main event.

## Mock interviews — two flavors, both needed

- [ ] **Linux/written-style** — simulate Canonical's Linux round + a written essay-style answer.
- [ ] **Networking-deep-dive-style** — simulate Cloudflare's networking round: TLS handshake, QUIC,
      DNS resolution, drawn from memory under time pressure.
- [ ] Do informal versions first (Phase 03), then formal timed full-loop versions with feedback
      (Phase 04). See [ROADMAP.md](../ROADMAP.md).

## Strongest available interview material, right now

The EROFS mount migration work is the best story available:
- The ELOOP/EINVAL kernel-level mount failures, with exact `dmesg` evidence, and the actual fixes.
- The mount-guard drop-order bug — root-caused via `journalctl` log ordering, not guessed at.
- Verified end-to-end on two structurally different real images (Alpine, Debian/Python), not just
  one trivial case.

Once cleared to share, this becomes a public writeup (Phase 03) — the single highest-signal piece
of content available for this specific direction.
