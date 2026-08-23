# 06 — Distributed Systems & System Design

## Verdict on paid courses

**Skip Educative/Grokking-style system-design interview courses.** They're built for generalist
CRUD-at-scale interviews (design Twitter, design a URL shortener), not kernel/infra roles, and are
worse value than the one book below given existing production distributed-systems experience.

## The one real purchase

- [ ] **Designing Data-Intensive Applications** (Kleppmann)
  - Part I — Foundations of Data Systems (reliability, scalability, data models, storage engines)
  - Part II — Distributed Data (replication, partitioning, **consensus** — this is the section
    that connects straight to the existing PolyBFT quorum/slashing/consensus-engineering
    background; recognize it as the same mechanism wearing a different name, not new material)
  - Part III — Derived Data (batch and stream processing)

## Optional supplement

- [ ] **System Design Interview, Vol. 1** (Alex Xu) — cheap, for interview-format mechanics only
      (how to structure a 45-minute answer), not for conceptual depth.

## The habit that actually builds this skill

Reading alone doesn't produce interview-ready system-design fluency — it's a spoken/written
skill that has to be practiced out loud, repeatedly, over months.

- [ ] **Weekly design narration.** Pick one system per week and narrate its design cold:
  bottlenecks, failure modes, what changes with more time. Alternate between:
  - **Your own systems** — the EROFS mount architecture, the matching engine's order book, PolyBFT
    quorum/replication. You can draw these as real answers, not hypotheticals.
  - **Target-company-shaped prompts** — a global edge cache (Cloudflare-shaped), a container
    runtime (Canonical-shaped), a hypervisor's memory-isolation model, an image distribution
    system, a replicated blob store, a GPU cold-start system.

This is the one habit flagged as worth protecting above everything else in the whole plan — see
[ROADMAP.md](../ROADMAP.md).
