# How a local AI model gets access, what it can reach, and what gets logged

This is the access model I run in my own lab. It exists to answer a question I
think most shops will be asking shortly: *when a model acts on its own, who
authorized it and what did it actually do?*

Nothing here touches client data. Everything runs against a fictional business I
built as a test environment.

---

## Why local first

The interesting part of agent governance is the part you can't see through an
API. If the model runs on my hardware, I can put a boundary around it and watch
what crosses that boundary. Cloud models aren't going away — but you learn the
control problem faster when you own both sides of it.

---

## 1. Identity — who the model is

The model is not a person and it is not me. It gets its own identity, the same
way a service account does.

- **One service identity per workflow**, not one shared identity for the whole lab
- Credentials live in a secret store — never in a prompt, never in a workflow node
- Human identity and agent identity stay separate

**Why it matters:** if the agent and I share one credential, every log line is
ambiguous, and no amount of logging fixes that after the fact. This is the same
reason you don't let four admins share one domain account.

## 2. Permissions — what it can reach

Default is deny. The model gets a named list, not a network.

- **Read:** only the specific paths and endpoints its workflow needs
- **Write:** narrower than read, and enumerated — not "the same place it reads from"
- **Blocked outright:** secret stores, host and hypervisor config, anything outside its own segment
- **Network:** reachable over the private overlay only. No inbound ports open to the internet.

**Why it matters:** this is least privilege with a different subject. The agent
gets what a contractor would get — the one share it needs, nothing adjacent.

## 3. Audit — what it did

Every action produces a record **outside** the model.

Each entry carries: timestamp, which service identity, which workflow, what it
touched, and what came back.

**The rule:** if an action isn't logged somewhere the model can't write to, it
didn't happen. A model that can edit its own audit trail has no audit trail.

## 4. Guardrails — what stops it

Actions fall into three tiers:

| Tier | Example | Behavior |
| --- | --- | --- |
| Allowed | Read a record, summarize a document | Runs, logged |
| Allowed with logging | Write to a scratch space, draft a message | Runs, logged, reviewable after |
| Requires approval | Send anything external, modify a record of truth, touch money | Blocks and waits for a human |

On an unexpected result the workflow **stops** rather than retrying blind. A
retry loop against a failing integration is how a small problem becomes a
pager at 3am.

**Why it matters:** autonomy without a stop condition isn't automation, it's
hoping.

## 5. Validation — did it actually work

The step most automations skip. A workflow that completed is not a job that got
done. Where I can, the lab checks the business outcome independently of the
workflow's own success signal — did the record actually change, did the file
actually land, does the total actually reconcile.

---

## Mapping to the enterprise equivalent

| In the lab | In production |
| --- | --- |
| Service identity per workflow | Service principals / managed identities |
| Named allow-list | RBAC, least privilege |
| External, append-only action log | Sign-in and audit logs |
| Approval tier before write actions | Conditional Access, change approval |
| Independent outcome check | Control testing, reconciliation |

---

## Current lab inventory

> **TODO — fill this in.** Hypervisor and container layout, which model runner
> and models, GPU host, where logs land and how long they're kept, and how the
> approval step is actually delivered. This is the only section that needs my
> specifics; everything above is the model itself.

## What I'd do differently

> **TODO — fill this in.** Two or three honest lines: what broke, what I
> over-built, what I'd cut. This is the section a hiring manager reads twice.
