# 04 — Containers & Virtualization

The direct extension of what the TinkerBlox/UltraEdge work already is — this folder is closest to
day-job overlap of anything in this repo.

## Container runtime internals

- [ ] **[OCI runtime-spec](https://github.com/opencontainers/runtime-spec)** + **[containerd](https://github.com/containerd/containerd)** docs —
      place the TinkerBlox sandbox precisely inside the kubelet → containerd → runc chain.
- [ ] **`runc`**, **`buildkit`** source — read, then target one for a first OSS PR
      (see [ROADMAP.md](../ROADMAP.md) Phase 02).
- [ ] **LXC/LXD** — Canonical's own container/VM manager, spans namespaces, confinement, security,
      filesystems, VMMs, and networking end to end.
- [ ] **[Nydus / Dragonfly](https://github.com/dragonflyoss/nydus)** — design docs plus the core
      mount path. This is the direct prior art the TinkerBlox EROFS migration is modeled on.

## Virtualization

- [ ] **QEMU/KVM fundamentals** — listed explicitly in real container/virt job postings in this space.
- [ ] **[RustVMM](https://github.com/rust-vmm)** — Canonical is actively staffing a hypervisor team
      built on this; read the source and design docs.

## Storage & networking pieces of the stack

- [ ] **Ceph** basics — distributed storage, named directly in real postings.
- [ ] **OVN/OVS** basics — software-defined networking underneath container/VM platforms.
