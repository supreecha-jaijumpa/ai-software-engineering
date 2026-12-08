# Session Log
> Last Updated: 2026-12-08
> Total Sessions: 2
> Current Streak: 1 day

---

## Current Status

| Field | Value |
|-------|-------|
| **Current Module** | 01 — AI Fundamentals (in progress) |
| **Current Level** | Level 1 — AI Fundamentals |
| **Overall Progress** | 2 / 10 L1 topics (Week 2 of 20) |
| **Next Topic** | 1.3 Input, output, cached input & the context window |

---

## Level 1: AI Fundamentals

| Topic | Status | Score | Date | Evidence / Notes |
|-------|--------|-------|------|------------------|
| LLMs — capabilities & limitations | ✅ | Pass | 2026-11-26 | Trust-map artifact committed in practice repo; teach-back on independent oracle vs mutation check |
| Tokens & tokenization | ✅ | Pass | 2026-12-08 | `/context` before/after measurement; filtered-read inference; unaided build-break prompt; teach-back on "not found ≠ not there" |
| Input, output, cached input & the context window | ⏭️ Next | — | — | — |
| Context window vs persistent project knowledge | 🔒 | — | — | — |
| Prompt engineering vs context engineering | 🔒 | — | — | — |
| System instructions & instruction hierarchy | 🔒 | — | — | — |
| Tool calling & tool-use cycles | 🔒 | — | — | — |
| Agentic AI — chat vs action-oriented workflows | 🔒 | — | — | — |
| Hallucinations, uncertainty & verification | 🔒 | — | — | — |
| Prompt injection & untrusted input (concepts) | 🔒 | — | — | — |

> Levels 2–6 + Capstone: 🔒 Locked — complete the current level first. See `plan/roadmap.md` for the full plan.

---

## Session History

| # | Date | Topic | Outcome | Score | Evidence / Notes |
|---|------|-------|---------|-------|------------------|
| 1 | 2026-11-26 | Setup + 1.1 LLM capabilities & limitations | Pass | — | Both test suites green from student's terminal; deliberate code defect caught on both sides; trust map committed |
| 2 | 2026-12-08 | 1.2 Tokens & tokenization | Pass | — | `/context` 45.1k→48.1k for a ~107 KB lockfile read; prompt written without a template |

---

## Homework Log

| Week | Homework | Status | Feedback |
|------|----------|--------|----------|
| 1 | Revisit real-work trust-map row after next AI-assisted UI task | Assigned | — |

---

## Skills Gained

### Concepts Understood
- Fluency ≠ correctness; out-of-context facts are guessed (1.1)
- Independent oracle vs mutation check — both needed for AI-written tests (1.1)
- Chars/token varies by content (hashes ≪ prose); a file's token cost ≠ the cost of the tool's filtered read (1.2)
- A claim that something is absent is only as good as coverage: "not found ≠ not there" (1.2)

### Claude Code Mechanisms Practiced
- `/context` before/after measurement to isolate one action's token cost (2026-12-08)

### Artifacts Built (configs, skills, hooks, workflows, evals)
- Practice repo skeleton: Next.js + Vitest, Go + Gin, one real test each (2026-11-26)
- Trust map — verification tier per task type (2026-11-26)

---

## Areas Needing Review
- Gives answers / "done" without reasons or evidence — needs prompting for the "why"
- First mutation attempt broke the test, not the code — corrected
- Prompt-writing relied on mentor's example; acceptance criteria not yet written unaided
- Real-work self-assessment ("nothing changed") left unexplained
- Still gives bare letters / "relates to X" instead of reasons; shows no arithmetic unless pushed (1.2)
- First teach-back answered the cost risk instead of the coverage risk; needed a scenario to redirect (1.2)
- Approval gates in prompts cover reads but not destructive writes (1.2)

---

## 2026-11-26
- Topic: Setup + 1.1 LLM capabilities & limitations
- Covered: Practice repo scaffold via Claude Code with a spec-style prompt (goal, contract, acceptance criteria, out-of-scope, process); agent self-check vs independent re-run; break-the-code vs break-the-test; next-token model, context gaps, training cutoff, probabilistic output; A/B/C verification tiers; independent-oracle rule
- Outcome: pass
- Evidence: go test and vitest output pasted from student's terminal; failure output after a deliberate defect in production code (both sides); trust map committed; teach-back identified that human-owned expected values (not mutation) catch a shared spec misreading
- Next: 1.2 Tokens (skim); review real-work trust-map row

## 2026-12-08
- Topic: 1.2 Tokens & tokenization (skim)
- Covered: tokens vs characters; chars/token by content type (prose ~4, lockfile/hash-heavy ~2–3); everything metered in tokens; model-specific tokenizers, so measure instead of hand-estimating; `/context` before/after measurement; a file's token cost vs the cost of the tool's filtered read; prompt design for a build break (error output first, `npm ls` instead of the lockfile, approval gate); "not found ≠ not there" and independent oracles for claims of absence
- Outcome: pass
- Evidence: `/context` 45.1k → 48.1k after asking Claude to read the ~107 KB lockfile, correctly inferred to be a filtered read (script-derived counts), not a full load; estimate corrected to ~43k tokens (30–50k range) with reasoning; build-break prompt written without a template; teach-back on the coverage risk after one redirect
- Next: probe the trust-map homework; 1.3 Input/output/cached tokens & the context window (skim), starting from the student's `/context` numbers
