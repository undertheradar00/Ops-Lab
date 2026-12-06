# Ops-Lab

A working lab for the layer that AI-enabled business operations are going to need: agent identity, least privilege, human approval, and an audit trail that holds up.

I work in IT operations — identity, Entra ID, M365, access auditing. I'm building toward the seat where someone has to answer, for a system that acts on its own: **who authorized this, what did it touch, and what stopped it when it went wrong?**

Everything here runs on my own hardware. No client systems are connected to it, and demo scenarios use a fictional business I built as a test environment.

---

## The loop I build against

```
Observe  →  Analyze  →  Recommend  →  Authorize  →  Execute  →  Validate  →  repeat
```

Most automation work stops at **Execute**. The two steps that decide whether a business can actually trust the system are **Authorize** — a human approved this, and there's a record — and **Validate** — the business outcome actually happened, not just that the API call returned 200.

Those two are the ones I'm interested in.

---

## Principles

- Every agent gets its own identity. Never a credential shared with a human.
- Default deny. An agent gets a named allow-list, not a network.
- If an action isn't logged somewhere the agent can't write to, it didn't happen.
- Sensitive actions require human approval, not a confidence score.
- A recommendation without evidence attached is an opinion.
- Technical success is not business success. Verify the outcome.
- Model-agnostic and engine-agnostic. No lock-in.
- Every automated path needs a manual fallback.

---

## What's in here

**Design**
- **[AXIS.md](AXIS.md)**: my own AI operations system, running daily on the homelab. It's v0 of the control plane, and this doc covers the plan for reproducing smaller child versions for businesses.
- **[homelab-access-model.md](homelab-access-model.md)** — how a local model gets access in my lab, what it can reach, what gets logged, and what stops it. It includes an honest table of where the lab meets the model and where it doesn't yet.
- **[privacy-boundary.md](privacy-boundary.md)** — local-first inference, three context tiers, and the three-layer sanitizer that runs before anything reaches a cloud model. Its weak spots are written up too.

**Write-ups from running it**
- **[Read-only audit of my own homelab](writeups/2026-11-homelab-security-audit.md)** — an unauthenticated API with the Docker socket mounted, a guest-writable share, and a firewall that Tailscale's chains were quietly bypassing. What I found, the fixes, and the risk I accepted on purpose.
- **[Postmortem: 31-hour outage from one storage host](writeups/2026-11-storage-outage-postmortem.md)** — SQLite on a soft NFS mount, a health check that died with the thing it checked, and the local-disk-plus-mirror fix.

## Up next

- **Audit log the agent can't write to.** Today the agent writes its own trace. Next, events go to an append-only sink on a different host, under a different identity.
- **Least-privilege runtime.** The agent service gets a dedicated non-root account, a locked-down secrets file, and eventually one credential per agent instead of one per service.
- **Approve-and-run for Medium-risk actions.** Today they fail closed. Next, they show the action, wait for a tap, run, and record who approved it.
- **External dead-man switch.** If the whole lab goes dark, something outside it notices.
- **Entra ID mover scenario.** A user changes roles, and the write-up shows old access, new access, what got removed, and the proof. This one is the enterprise version of the same identity questions.
- **Account state check.** Read-only identity triage tooling. Private pending employer sign-off; happy to walk through it.

---

## Stack

**Running today:** Proxmox (LXC) · Tailscale mesh · Ollama on a local GPU · Python/FastAPI agent service · n8n · ChromaDB · NFS · iptables/systemd · SQLite

**Where it's headed:** control plane v0 · PostgreSQL + pgvector · append-only event logging · RBAC and policy enforcement · Entra ID integration

---

Little Rock, AR
