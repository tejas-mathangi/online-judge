# Verdict — online judge · restart brief

Everything needed to pick this project back up from zero. Read this top to bottom once,
then start Phase 0 or Phase 1. Nothing else is required.

---

## What I'm building

A sandboxed, queue-based **online judge**: the thing that sits between clicking Submit on
Codeforces and seeing a verdict. It accepts source code, compiles and runs it against
test cases inside an isolated container, and returns one of
**AC / WA / TLE / MLE / RE / CE**.

**Why:** it's a resume and interview project, not a product. The value is being able to
talk for three minutes about sandboxing, queues, and failure modes without notes. Code
that I can't explain is worth nothing here.

**Target:** 4–5 weeks at 1–2 hours a day, alongside applications, DSA, and contests.

---

## Why the first attempt stalled (read this, it's the important part)

The first run died from doing too many things at once: foundations reading, Django
scaffolding, a decisions log, learning notes, a bug log, LinkedIn drafts, and GitHub
setup — all inside two sessions. Each piece was fine. Together it stopped feeling like
building and started feeling like admin.

**What to do differently:**

1. **One phase per sitting. Nothing else.** Don't touch the next phase, the README, or
   LinkedIn until the current phase's break-it checklist passes.
2. **Defer the meta-work.** The notes and decisions log matter, but write them *at the
   end* of a phase, in five minutes, not alongside the code.
3. **GitHub and LinkedIn are Phase 6 concerns.** Commit locally as you go. Push once
   there's something worth looking at (after Phase 2). Posting can wait.
4. **If you feel lost, the phase is too big.** Cut it in half and ship the half.

---

## Current state: nothing to resume, by choice

The first attempt is archived at `~/Desktop/Online Judge (archived v1)` — a git repo with
6 clean commits, Phase 0 and Phase 1 complete and working. Nothing is lost; it's there if
you want to look something up.

**But start fresh in this folder.** Re-typing Phase 1 is a ~90-minute exercise and you'll
understand it far better the second time, now that you know what it's supposed to do.
That's the point of restarting rather than continuing.

If you'd rather resume instead of rebuild:
```bash
cp -R "/Users/200574/Desktop/Online Judge (archived v1)/." /Users/200574/Desktop/judge/
```

---

## The six phases

| Phase | What | Days | Done when |
| --- | --- | --- | --- |
| **0** | Foundations: processes, signals, namespaces, cgroups, queues | 2–3 | you can answer the 4 questions below without notes |
| **1** | Bare-bones runner: `POST /run`, subprocess, no sandbox | 3–4 | Python + C++ run, with `TIMEOUT` / `COMPILE_ERROR` / `RUNTIME_ERROR` working |
| **2** | Real sandboxing: Docker, resource limits | 4–5 | fork bomb, memory bomb, and network access all fail safely |
| **3** | Queue + workers: Redis, async submissions | 3–4 | 50 submissions at once, API still instant, killing a worker loses nothing |
| **4** | Database + verdicts: Postgres, per-test results | 3–4 | real problems seeded, AC/WA/TLE correct on the right test number |
| **5** | Frontend: editor, verdict view, history | 3–4 | you can use it in a browser end to end |
| **6** | Polish + deploy: CI, rate limits, HTTPS, README | 2–3 | a live link a stranger can click |

Phase 2 is the one that makes this project impressive. Phases 5 and 6 are the ones that
make it *clickable*. Don't skip either.

---

## Decisions already made — don't re-litigate these

| # | Decision | Why |
| --- | --- | --- |
| D-001 | **Docker** containers for the sandbox | namespaces + cgroups behind one documented CLI; every flag maps to a named attack. Rejected gVisor/Firecracker (too heavy) and nsjail/`isolate` (Linux-only, needs root) |
| D-002 | Enforce the time limit **from outside** the container | the sandbox boundary is the trust boundary; anything inside it is attacker-controlled. Also the only way to tell TLE from MLE |
| D-003 | **Django + DRF** for the API | spend the learning budget on sandboxing and queues, not a second web framework. Admin panel seeds problems for free in Phase 4. Worker is a management command, not a view |
| D-004 | **Raw Redis** for the queue, not Celery | Celery hides acknowledgement, visibility timeouts and job reclaiming — which are the only parts worth understanding. Start with `BRPOPLPUSH`, move to Streams |
| D-005 | The unit of execution is a **process group**, not a process | `subprocess.run(timeout=)` kills only the direct child, and untrusted code forks. See finding #4 below |
| D-006 | Verdicts never key off a **specific signal** | any non-zero exit or any signal is `RUNTIME_ERROR`; the signal name is diagnostic only. See finding #5 |

Keep a `DECISIONS.md` from day one and add to it *before* writing each phase's code. Two
or three lines: what I chose, what I rejected, why. That file is what you lean on in
interviews.

---

## Findings worth keeping from the first attempt

These were learned the hard way. They're the difference between this sounding like a
tutorial project and sounding like engineering.

**1. Exit code 137 is ambiguous, and it's the trap question.**
137 = 128 + 9 = "killed by SIGKILL". Both an out-of-memory kill *and* your own timeout
kill produce it. You cannot tell MLE from TLE from the exit code. You need out-of-band
state: a flag for "did *my* timer fire?" and the container runtime's `OOMKilled` boolean.
Check memory first, then time.

**2. Capping CPU while timing by wall clock is a bug.**
`--cpus=0.5` doesn't kill anything — it freezes tasks until the next cgroup period, so
the same work takes *more* wall-clock time. A wall-clock limit then fails submissions
because of your own throttling, and verdicts start depending on server load. Either
measure CPU time, or give each submission a full core and cap *concurrency* instead.
Decide this deliberately in Phase 2.

**3. If the expected output is reachable from inside the sandbox, the sandbox is
pointless.**
The attack nobody lists: submitted code finds the answer key and prints it, scoring AC
without solving anything. Test input goes in on **stdin**, expected output never enters
the container, comparison happens in the worker. This one is specific to judges.

**4. `subprocess.run(timeout=)` kills one process; untrusted code forks.**
A submission that spawns a background child and exits came back as `TIMEOUT` at 2010 ms
*with its output captured correctly* — and the grandchild was still running afterwards.
Two bugs at once: the timeout killed only the direct child, **and** the grandchild
inherited a copy of the stdout pipe's write end across `fork`. `communicate()` reads
until EOF, and EOF needs *every* copy of that fd closed — so the read blocked for the
full limit on a program that finished in 40 ms.
Fix: `start_new_session=True` (child becomes its own process-group leader, pgid == pid)
plus `os.killpg(pid, SIGKILL)` on timeout *and* in a `finally`.
The debugging lesson: complete output and a timeout can't both be about runtime, so the
bug had to be in the *reading*, not the running. When two symptoms contradict each other,
the contradiction is the evidence.

**5. `-O2` makes undefined behaviour unpredictable.**
Measured, on the same two programs:

| Program | `-O0` | `-O2` |
| --- | --- | --- |
| `*(int*)nullptr = 1` | 139 / SIGSEGV | **132 / SIGILL** (clang emits a `ud2` trap) |
| `return 5/0` | 136 / SIGFPE | **144, no signal at all** |

At `-O2` the compiler *sees* the UB and either traps or constant-folds it into a garbage
normal return. Judges compile with `-O2`, so verdict logic built on specific signals is
wrong on exactly the cases it was written for.

**6. A time limit bounds execution, not resource consumption.**
`while True: print("x"*1000)` against a 2-second limit produced a **504 MB response and a
17-second request**. The program was killed on time; everything expensive happened after
— buffering half a gigabyte and serialising it to JSON. Cap output at ~64 KB and
truncate.

**7. Three conventions for the same fact.**
A SIGKILLed process is `-9` to Python's `subprocess`, `137` to a shell and to
`docker inspect`, and a *termination signal* (not an exit code at all) to the kernel.
Normalise to `128 + N` internally and return the signal name separately.

**8. Smaller ones.**
Decode program output as bytes with `errors="replace"` — submitted code isn't obliged to
emit valid UTF-8, and `print(os.urandom(100))` would otherwise crash the judge. Use
`communicate()`, never hand-rolled pipe I/O (deadlocks at 64 KB). Use `perf_counter()`,
not `time.time()`. Scrub temp paths out of tracebacks — they leak your username and
directory layout. Validate code size in the serializer, in **bytes**, before anything
touches the filesystem. Set `trim_whitespace=False` on the code field, because leading
whitespace is syntax in Python.

**9. Two gotchas specific to this setup.**
Trimming `django.contrib.auth` out of `INSTALLED_APPS` makes every DRF request 500,
because the default `SessionAuthentication` imports it — and `manage.py check` still
passes, which is the misleading part. And `#include <bits/stdc++.h>` fails on macOS: it's
a GNU libstdc++ internal header and macOS `g++` is Apple clang. Don't shim it; Phase 2's
Linux container has real GCC.

---

## Phase 0 self-check

Answer these out loud before writing code. If you can't, you're not done with Phase 0.

1. What is the difference between a container and a virtual machine?
2. What does a cgroup memory limit actually do when a process exceeds it?
3. Why must the API not execute code inside the request handler?
4. What exit code means "killed for using too much memory" — and why is that a trap?

Short answers: (1) a container is processes sharing the **host kernel**, isolated by
namespaces, cgroups, seccomp and capabilities; a VM runs its own guest kernel on a
hypervisor — escaping a container needs one kernel bug, escaping a VM needs two.
(2) the kernel tries to reclaim pages, then the **cgroup OOM killer** sends an
uncatchable SIGKILL to a process *in that cgroup only*; because Linux overcommits, the
kill happens when pages are first *touched*, not at `malloc`.
(3) judging takes seconds, HTTP should take milliseconds — in-request judging ties up
connections, times out at proxies, spawns unbounded containers under load, and loses
submissions on deploy. (4) see finding #1.

---

## Machine state (as of 2026-10-04)

Installed: `python3` 3.12.7 (anaconda), `clang++` 17 (as `g++`), `node` 22, `git`, `gh`
(**not** authenticated).

**Not installed — needed from Phase 2 on:** Docker, `redis-cli`, `psql`.

```bash
brew install --cask orbstack
```

OrbStack over Docker Desktop on a Mac: much lighter, same CLI. Note that macOS has no
namespaces or cgroups — those are Linux kernel features, so your containers run inside a
hidden Linux VM. On the Linux VPS in Phase 6 that extra VM layer disappears, which means
**the sandbox is genuinely weaker in production than in development**. Worth a line in
`DECISIONS.md`.

---

## Still outstanding from last time

- **GitHub:** never authenticated, so nothing was ever pushed. Deferred to after Phase 2
  — there's nothing worth showing before the sandbox works.
- **LinkedIn:** six post drafts exist in the archived repo at `notes/linkedin.md`,
  structured one per phase. Post 1 (on finding #1 above) is ready to go whenever. The
  direction that matters: post *findings*, not progress; the hook is the first 200
  characters; LinkedIn renders no markdown, so use CAPS headers and `•` bullets.

---

## How to start the next session

Open a new chat in this folder and say something like:

> I'm building a sandboxed online judge. Read README.md in this folder for the plan,
> the decisions already made, and the findings from my first attempt. I want to do
> **Phase 1 only** this session: a Django + DRF `POST /run` endpoint that writes code to
> a temp dir, compiles C++ with `-O2`, runs it with a 2-second wall-clock limit in its
> own process group, and returns OK / COMPILE_ERROR / RUNTIME_ERROR / TIMEOUT. Teach me
> the parts I need to understand as we go, and don't start Phase 2.

The loop for every phase, in order:

1. **Learn** the phase's concepts (20–60 min) before opening the editor.
2. **Decide** the design yourself and write it in `DECISIONS.md` — what, and why.
3. **Describe your design**, not your goal. Not "build the sandbox" but "each submission
   runs in a fresh container with no network, a 256 MB cap, and a PID limit of 64 —
   implement that and explain each flag."
4. **Break it on purpose** and confirm the behaviour with your own eyes.
5. **Explain it out loud** without looking at the code.
6. **Commit**, with a real message. Write the phase's notes. Then stop.

A good habit: for any line you don't fully understand, ask "what would break if I
removed this?"
