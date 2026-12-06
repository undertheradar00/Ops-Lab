# Ops-Lab

A working lab for the layer that AI-enabled business operations are going to need: agent identity, least privilege, human approval, and an audit trail that holds up.

I work in IT operations — identity, Entra ID, M365, access auditing. I'm building toward the seat where someone has to answer, for a system that acts on its own: **who authorized this, what did it touch, and what stopped it when it went wrong?**

Everything here runs on my own hardware against a fictional business I built as a test environment. No client data, ever.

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

- **[homelab-access-model.md](homelab-access-model.md)** — how a local model gets access in my lab, what it can reach, what gets logged, and what stops it.

## Up next

- **Control plane v0** — register a workflow, collect its events, detect when it fails. Detection first; recommendations and approved actions come after that works.
- **Account state check** — read-only identity triage tooling. Private pending employer sign-off; happy to walk through it.

---

## Stack

**Running today:** Proxmox · local LLM inference · n8n

**Where it's headed:** Python / FastAPI control plane · PostgreSQL + pgvector · structured event logging · RBAC and policy enforcement

---

Little Rock, AR
