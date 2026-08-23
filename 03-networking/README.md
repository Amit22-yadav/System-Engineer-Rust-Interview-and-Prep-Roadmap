# 03 — Networking

The single biggest new-ground gap for this direction, and the explicit gate in Cloudflare's
interview loop — the networking round is the stated differentiator between strong and weak
candidates there.

## Core topics

- [ ] **TCP congestion control** — Reno, Cubic, BBR.
- [ ] **TLS 1.3 handshake + 0-RTT tradeoffs** — practice drawing it from memory, not just reading
      about it. [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — skim for structure, not every byte.
- [ ] **HTTP/2 multiplexing vs HTTP/3 QUIC.**
- [ ] **DNS resolution path, DNS over HTTPS/TLS.**
- [ ] **Anycast routing, BGP path-selection basics.**

## Build these, don't just read about them

These are real interview problem shapes at Cloudflare, not abstract theory:

- [ ] **Rate limiter** — implement fixed window, sliding window, and token bucket variants.
- [ ] **Connection pool** — fairness and timeout constraints; know exactly what happens when the
      pool is exhausted.

## Reading

- [ ] **[High Performance Browser Networking](https://hpbn.co/)** — free online.
- [ ] **Cloudflare engineering blog** — Pingora, QUIC, DDoS mitigation, Workers architecture posts.
      Treat this as a **standing weekly habit**, not a one-time read — it's explicitly what
      Cloudflare expects candidates to already be current on.
- [ ] **[Julia Evans's networking zines](https://wizardzines.com/)** — approachable supplementary material.
