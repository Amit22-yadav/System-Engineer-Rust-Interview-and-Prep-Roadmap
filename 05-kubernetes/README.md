# 05 — Kubernetes

A confirmed gap — not covered by the TinkerBlox work (a custom, non-K8s sandbox), but a recurring
explicit requirement across real postings in this space (Canonical's Kubernetes technical
discussion round, Viking Enterprise's CRD/Operator-heavy role, and others).

Scope note: the goal here is not "become a Kubernetes platform engineer." It's the CRI/CNI/CSI
*contract layer* — how a kubelet talks to a runtime — since that's what places TinkerBlox's work
precisely on the map for interviewers, plus enough operator-development experience to speak
credibly to it.

- [ ] **CRI, CNI, CSI specs** — read the interfaces, not a full Kubernetes admin course.
- [ ] **Hands-on**: spin up `kind` or `minikube` locally.
- [ ] **Write a small CRD + Operator** — even a toy one. This is the concrete, demonstrable unit
      that closes the gap; reading alone doesn't count for this one.
- [ ] **Kubeflow, Prometheus** — awareness-level only, named in real postings alongside K8s.



