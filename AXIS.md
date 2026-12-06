# AXIS: my own AI operations system, and v0 of what I want to build for businesses

AXIS is the AI system I run on my homelab. I send it plain-language messages
from my phone. It works out what I mean and hands the job to a specialist
agent: capture a note or task, log a payment, answer a question about my own
history, check the health of the stack, or plan tomorrow's three tasks.

It's also a prototype. The business I'm building is about **managing,
governing and verifying AI-enabled operations** for small businesses. AXIS is
that idea pointed at the one operation I'm allowed to break: my own.

> **Customer zero is me.** Build it internally, run it on real work, find out
> what fails, and only then reproduce smaller "child" versions for businesses.

---

## Why build it on myself first

- **The failures are cheap and they're mine.** When AXIS went down for 31 hours
  ([postmortem](writeups/2026-11-storage-outage-postmortem.md)), the only person
  affected was me. That's the lesson I'd rather learn here than in a client's
  office.
- **Real use beats demo use.** A demo runs the happy path once. AXIS runs every
  day, against my actual tasks and habits, so it hits the edge cases a demo
  never would: misroutes, dropped words in dictation, a database on a network
  share that vanished.
- **I own both sides of the boundary.** Local models on my hardware, my
  network, and my data mean I can watch what crosses into the cloud and stop it.
  See [privacy-boundary.md](privacy-boundary.md).
- **It forces the governance questions early.** Once a system can write to
  your task list and your finance records, "who approved that?" stops being
  theoretical.

---

## How a message flows

```
phone (Telegram, single-user allowlist + webhook secret)
   │
   ▼
AXIS router (Python / FastAPI)
   ├─ 1. greeting / help ............ deterministic pattern → reply
   ├─ 2. capture / log / save ....... deterministic pattern → capture agent
   ├─ 3. spent / paid / earned ...... deterministic pattern → finance agent
   └─ 4. anything else .............. semantic cache → local router model → agent
                                                                     │
          risk tier check (Low runs · Medium/High block or ask) ◄────┘
                                                                     │
          agent does the work → reply → structured trace + daily log
```

**Deterministic first, LLM last.** If the trigger words are predictable, a
pattern handles it. That's faster and free, and the message content can't steer
those routes. The local model only sees what the patterns couldn't place, and
a similarity cache answers repeat questions without calling a model at all.

**Local first, cloud by exception.** Routing, classification, extraction and
dictation cleanup all run on a local GPU. A cloud model is a deliberate
escalation through a single gateway, after redaction and a leak guard.

---

## What it does day to day

| Capability | What happens | Status |
| --- | --- | --- |
| Capture | A local model classifies free text (task, lead, note, idea, contact, content) and files it in the right database. | Live |
| Finance log | "Paid $40 for…" becomes a structured transaction record. | Live |
| History questions | Answers "what did I decide about X?" from my own notes and logs. Local only, read-only. | Live |
| Daily 3-task loop | A single task database is the source of truth. A night-before picker offers tomorrow's 3 (one is the must-do), and buttons record done, swap, can't or rest. | Live (v2 paused) |
| Health watch | Checks 5 services plus backup freshness every 5 minutes and alerts after 2 failures. | Live |
| Dictation cleanup | Cleans up voice-to-text locally and flags words the model may have dropped. | Live |
| Misroute correction | `/wrong <agent>` records ground truth for tuning the router. | Live |
| Script execution | Shows the exact script and runs it only after a Confirm tap. | Live, gated |
| Homelab SRE agent ("Warden") | Long-running agent that owns lab health over weeks, with approval on every write. | Designed, not built |

---

## AXIS mapped to the control-plane loop

The loop the business is built on is
**Observe → Analyze → Recommend → Authorize → Execute → Validate**. Here's
how far AXIS actually gets at each step:

| Step | In AXIS today | Honest status |
| --- | --- | --- |
| Observe | Every routing decision and agent run goes to a structured trace. The health watch covers the stack. | Partial: it covers AXIS itself, not the automations around it |
| Analyze | Misroute corrections collected as ground truth. Daily logs. | Early: collected, not analyzed yet |
| Recommend | The night-before picker recommends tomorrow's tasks from the backlog by rules. | Partial: rule-based, no evidence-backed runbooks |
| Authorize | Risk tier per agent. Medium/High fail closed. Scripts need a Confirm tap. | Partial: no general approve-and-run, no approval record |
| Execute | Specialist agents write to the right system. | Working |
| Validate | Writes fail loudly on errors. Bulk imports read back what they wrote. | **Gap**: few business-outcome checks |

The **Authorize** and **Validate** columns are where AXIS is weakest. They're
also where the business says it's different. That's on purpose: it tells me
exactly what to build next. The full list is in
[the access model's status table](homelab-access-model.md#where-the-lab-actually-stands).

---

## What I cut, and why

At its peak AXIS had 20+ agents: planners, cadence trackers, scoreboards,
content tools. Most of them were built because I could, not because I used
them. I ran a cut-down pass and kept only what earns its keep. The rule now
is that **every task the system tracks has to score against a real goal**
(business, money, career, learning, voice, health), or it gets paused or cut.

Lesson: an AI system grows by accretion faster than any codebase I've worked
on, because building a new agent is cheap. Governance has to be cheaper still,
or it never gets built.

---

## Parent and children: reproducing AXIS for a business

**The idea:** AXIS is the parent. A business gets a **child instance**, a
smaller copy built from the same core. It's tuned to that business's workflows
and runs in that business's environment, under that business's identities.

This follows where things are going. Small businesses are adopting AI agents
and automations faster than they're adopting any way to watch, govern or fix
them. Most of them won't hire for that. Someone running a managed version of
it, built and tested in-house first, fills that gap.

### What gets reused vs. what each child owns

| Reused from the parent (the core) | Owned by each child |
| --- | --- |
| Deterministic-first router and dispatch pattern | Its own agents and workflows (invoicing, intake, scheduling, …) |
| Risk tiers and the approval flow | Its own approval policy: who approves what |
| Redaction, context tiers and the leak guard | Its own data, kept in its own environment |
| Health watch and backup/mirror pattern | Its own identities and secrets |
| Trace format and the audit approach | Its own integrations (its CRM, its books, its email) |
| Runbooks: restore, rollback, incident write-up | Its own business-outcome checks |

### Rules a child instance has to follow

1. **The child runs where the client's data lives.** Not on my lab.
2. **Client data stays with the client.** The parent sees health and metadata
   only (is it up, did a workflow fail, what's waiting for approval), never
   the contents.
3. **Every agent in a child has its own identity.** No credential is shared
   with a human or with another agent.
4. **Medium and High-risk actions need a named human approver** at the client,
   with a record.
5. **Children differ by configuration, not code forks**, so a fix in the core
   reaches every child.
6. **Every automated path has a manual fallback** the client can run without me.

### What has to be true before the first child

AXIS is single-tenant today and has my personal assumptions baked in. Before
a copy of it goes anywhere near a business:

- [ ] Per-agent identities instead of one service holding every secret
- [ ] An audit log on a separate host that the agent can't write to
- [ ] Approve-and-run for Medium-risk actions, with an approval record
- [ ] An external dead-man switch (something outside the system notices when it dies)
- [ ] Sanitizer fails closed when it's unsure
- [ ] Per-business settings in config, not in code
- [ ] One-command install and a restore that's actually been tested
- [ ] First child built for the fictional test business, end to end, before a real one

None of these are done yet. That checklist *is* the roadmap.

---

## Stack

Proxmox (LXC) · Tailscale mesh · Python / FastAPI · Ollama on a local GPU
(router + classifier models) · ChromaDB (semantic cache, notes retrieval) ·
SQLite (task state, local disk + 15-minute mirror) · NFS + markdown memory
files · n8n · Telegram as the interface · one cloud gateway for escalations.

**Related:** [access model](homelab-access-model.md) ·
[privacy boundary](privacy-boundary.md) ·
[security audit](writeups/2026-11-homelab-security-audit.md) ·
[outage postmortem](writeups/2026-11-storage-outage-postmortem.md)
