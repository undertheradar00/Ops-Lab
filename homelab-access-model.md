# Homelab: how a local AI model gets access, what it can reach, and what gets logged

This is the lab I run at home. It exists so I can answer a question I think most
shops will be asking within two years: *when a model acts on its own, who
authorized it and what did it actually do?*

Nothing here touches client data. Everything below runs against a fictional
business I built as a test environment.

---

## 1. The box

| Layer | What runs on it |
| --- | --- |
| Hypervisor | Proxmox VE |
| Containers / VMs | `<FILL: list the CTs and VMs you care about — id, purpose>` |
| Local inference | `<FILL: model runner + which models>` |
| Automation | n8n |
| GPU host | `<FILL: name + card>` |

Why local first: the interesting part of agent governance is the part you can't
see through an API. If the model runs on my hardware, I can put a boundary
around it and watch what crosses it.

## 2. Identity — who the model is

The model is not a person and it is not me. It gets its own identity, the same
way a service account does.

- One service identity per workflow, not one shared identity for the whole lab
- Credentials live in `<FILL: secret store — Bitwarden / env / vault>`, never in
  a prompt and never in a workflow node
- Human identity and agent identity stay separate so the audit trail can tell
  them apart

**Why it matters:** if the agent and I share one credential, every log line is
ambiguous and no amount of logging fixes it after the fact.

## 3. Permissions — what it can reach

Default is deny. The model gets a named list, not a network.

- Read access: `<FILL: which paths / APIs>`
- Write access: `<FILL: narrower — what it may change>`
- Blocked outright: `<FILL: e.g. credential stores, host config, anything
  outside its subnet>`
- Network: reachable only over `<FILL: Tailscale / internal bridge>`; no
  inbound ports open to the internet

**Why it matters:** this is least privilege with a different subject. The agent
gets the same treatment a contractor would — the one share it needs, nothing
adjacent.

## 4. Audit — what it did

Every action the model takes produces a record outside the model.

- What gets written: timestamp, which service identity, which workflow, what it
  touched, what came back
- Where it goes: `<FILL: log destination>`
- Retention: `<FILL>`

The rule I hold to: **if an action isn't logged somewhere the model can't
write to, it didn't happen.** A model that can edit its own audit trail has no
audit trail.

## 5. Guardrails — what stops it

- Actions split into *allowed*, *allowed-with-logging*, and *requires my
  approval*
- `<FILL: how approval actually works — Telegram prompt, n8n wait node, etc.>`
- Failure behavior: on an unexpected result the workflow stops rather than
  retrying blind

**Why it matters:** autonomy without a stop condition isn't automation, it's
hoping.

---

## What I'd do differently

`<FILL: 2–3 honest lines. What broke, what you over-built, what you'd cut.
This section is the one a hiring manager reads twice.>`

---

## Mapping to the real thing

| Lab | Enterprise equivalent |
| --- | --- |
| Service identity per workflow | Service principals / managed identities |
| Named allow-list | RBAC, least privilege |
| External action log | Sign-in and audit logs |
| Approval step before write actions | Conditional Access, change approval |
