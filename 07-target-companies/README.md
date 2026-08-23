# 07 — Target Companies

**This is a category, not a two-company list.** Cloudflare and Canonical are the two best-documented
examples — real current postings, real published interview-process detail — but the actual target
is the whole space of companies doing kernel-adjacent container/virtualization/edge-networking work
in Rust or Go, which is also exactly what TinkerBlox does.

## Well-documented examples (used to build the interview-prep detail in this repo)

- **Canonical** — [Containerization & Virtualisation Engineer](https://canonical.com/careers/5172247),
  [Golang System Software Engineer – Containers/Virtualisation](https://canonical.com/careers/4960407).
  Kernel-to-userspace container/virt work: LXC/LXD, containerd/runc, QEMU/KVM, RustVMM, Kubernetes,
  Ceph, OVN/OVS.
- **Cloudflare** — rolling systems engineer openings at
  [cloudflare.com/careers/jobs](https://www.cloudflare.com/careers/jobs/) (filter Engineering; req
  IDs churn fast, check directly). Rust/networking-heavy — Pingora, QUIC, Workers.

## The broader category — worth watching, not yet deep-researched

- **Container/OCI runtime & orchestration**: Docker, Red Hat (podman/CRI-O/OpenShift), Isovalent
  (Cilium), Chainguard, Sysbox, Kata Containers ecosystem
- **Edge/networking infra**: Fastly, Akamai — same shape of problem as Cloudflare
- **Rust-heavy infra shops**: Oxide Computer, HashiCorp, Neon, Turso, ClickHouse
- **GPU-fleet infra** (different layer — physical cluster ops, InfiniBand/NVLink, bare-metal
  provisioning, not yet covered by this plan): Together AI. Real posting reviewed; requires
  Kubernetes + Terraform/Ansible + GPU/InfiniBand exposure not currently in scope here — flag for
  a dedicated track if this becomes a real target rather than an example.
- **Kubernetes-operator-heavy infra**: Viking Enterprise Solutions (CRDs/Operators/CNI/CSI, storage
  platforms) — same Kubernetes gap as above.
- Other real postings surfaced during research: Truss (Senior Infrastructure Engineer, Rust,
  remote), Turing (remote Rust/C++ cloud infra)

## Standing habit — quarterly market check-in

Every ~6–8 weeks, run these searches yourself and skim 10–15 results, not to apply, just to catch
which required skills keep recurring:

- `"Rust" "systems engineer"`
- `"Rust" "infrastructure engineer"`
- `"Rust" "distributed systems"`
- `"Rust" "kernel"` OR `"Rust" "container runtime"`

This is how the Kubernetes gap and the Ceph/OVN/QEMU-KVM gaps got caught early instead of at month 12.
