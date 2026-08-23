# 01 — Operating Systems & Linux

Comprehensive foundation, not a triage list — full coverage this time.

## Core reading

- [ ] **[Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)** (OSTEP) —
      free, full text. Read front to back: virtualization (CPU scheduling, memory/paging),
      concurrency (threads, locks, condition variables), persistence (file systems, journaling,
      crash consistency, log-structured FS). The persistence part is the highest-value section for
      this specific direction — maps directly onto the EROFS/OverlayFS work already shipping — but
      read the whole book, not just that part.
- [ ] **The Linux Programming Interface** by Michael Kerrisk — the practitioner's reference:
      syscalls, processes, signals, threads, IPC, sockets, file systems. Denser than OSTEP and more
      reference-like; keep it open next to the terminal rather than reading linearly start to finish.

## Hands-on kernel engineering

- [ ] **[MIT 6.S081 — Operating System Engineering](https://pdos.csail.mit.edu/6.828/2020/schedule.html)** —
      free lectures + labs building real kernel features on xv6, a teaching OS. The most-cited
      formative course among working kernel/systems engineers. Do the labs, not just the lectures.

## Video, if a structured course helps more than a book

- [ ] **[Neso Academy — Operating System playlist](https://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O)** —
      clear conceptual explanations, good as a 1–2 week warm-up before OSTEP/6.S081 if core CS
      fundamentals (processes, scheduling, deadlocks, memory management) feel shaky. Preferred over
      Gate Smashers' OS playlist, which is optimized for GATE-exam pattern recall rather than
      genuine understanding.

## Linux internals specific to this work

- [ ] **`man 7 namespaces`, `man 7 cgroups`** — read, then actually run `unshare`, `nsenter`,
      `cgcreate` by hand, not just read about them.
- [ ] **Kernel docs — `overlayfs.rst`, EROFS** — the theory behind the ELOOP/EINVAL mount failures
      already debugged in the TinkerBlox EROFS work.
- [ ] **Practice explaining container vs VM cold**, out loud, under 2 minutes — a real question in
      Canonical's Linux interview round (see [08-interview-prep](../08-interview-prep/README.md)).
