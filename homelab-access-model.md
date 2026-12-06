# How a local AI model gets access, what it can reach, and what gets logged

This is the access model I run in my own lab. It exists to answer a question I
think most shops will be asking shortly: *when a model acts on its own, who
authorized it and what did it actually do?*

No client systems are connected to this lab. Demo scenarios run against a
fictional business I built as a test environment.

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

## Where the lab actually stands

The model above is the target. This is the honest status today. I'd rather show
the gap than claim a control I don't have.

| Control | Status | What's real today |
| --- | --- | --- |
| Separate agent vs human identity | Partial | Agents call external services through their own API integrations, never my personal login. But **one** service holds every agent's secrets, and that service still runs as root. Neither the agents nor the service have their own least-privilege OS identity yet. |
| Secrets out of prompts and workflow nodes | Partial | Secrets live in one env file loaded at startup, never in prompts. The config has no defaults for secrets, so a missing one fails loudly. The file's permissions are looser than they should be, and that's on the fix list. |
| Default-deny network | Partial | Storage-host ports are firewalled to the one client that needs each of them (details in [the audit write-up](writeups/2026-11-homelab-security-audit.md)). The only internet-facing path is the chat webhook, which is authenticated and sits behind a reverse proxy. Everything else rides a private mesh overlay. Not every host is default-deny yet. |
| Authenticated entry points | Done | Chat webhook: secret token plus a single-user allowlist. Internal API: a shared token compared in constant time. |
| Approval tiers | Partial | Every action is tagged Low, Medium or High. Low runs. Medium and High **block**. Script execution shows the exact script and waits for a Confirm tap. A general approve-and-run path for Medium actions isn't built, so they fail closed. |
| Audit outside the model | **Gap** | Every routing decision and agent run is written to a structured JSONL trace and a daily log. But the agent service writes those itself, to a share it can also modify. By my own rule that isn't an audit trail yet. |
| Outcome validation | Partial | Writes call `raise_for_status` and bulk imports read their writes back. Routing mistakes get a one-tap correction that feeds a separate ground-truth file. Most workflows still don't check the business outcome. |
| Privacy boundary for cloud calls | Done | See [privacy-boundary.md](privacy-boundary.md). Payloads go through deterministic redaction, then a local-model check, then a hard-fail guard if any internal marker survives. |

---

## Current lab inventory

Specific addresses and host IDs are left out on purpose.

**Hypervisor:** one Proxmox node running unprivileged LXC containers, one job each:

| Container role | What runs there |
| --- | --- |
| Edge / admin | Reverse proxy, password vault, uptime monitor, container UI (Docker) |
| Automation | Self-hosted n8n |
| Agent service | Python/FastAPI agent router. A chat message comes in, deterministic rules run first, a local LLM classifies the rest, and the message is handed to one specialist agent. |
| Build box | Where code is written, reviewed and pushed. No inbound client traffic. |

**Storage host (separate machine):** an NFS export for agent memory (markdown
identity, working-state and daily-log files), a ChromaDB vector store used as a
semantic cache, MinIO object storage, and Syncthing for the notes vault.

**Inference:** a GPU desktop (RTX 5060, 8 GB) running Ollama. A small custom
router model does intent routing and a Mistral-based model does classification
and extraction. Cloud models are a deliberate escalation through one gateway,
never the default.

**Network:** a Tailscale mesh between all nodes. The one inbound path from the
internet is the chat webhook, which is authenticated and sits behind a reverse proxy.

**Approvals:** delivered as inline buttons in a private Telegram chat. The
approval prompt shows the full action, and anything too long to show in full is
never offered for confirmation.

**Logs:** structured JSONL traces and per-day markdown logs on the storage
host. journald is capped at 500 MB / 3 months per host. The task database
lives on the agent host's local disk and is mirrored to storage every 15 minutes.

**Patching:** unattended *security-only* upgrades with no auto-reboot. Reboots
are mine to schedule.

## What I'd do differently

- **I put the task database on a network share.** SQLite on a soft NFS mount
  worked until the storage host hung. Then the whole agent system was down for
  31 hours and nothing alerted me. The fix and the lesson are in
  [the outage write-up](writeups/2026-11-storage-outage-postmortem.md).
- **I over-built before I governed.** I had 20+ agents and features before I had
  an approval path for Medium-risk writes or an audit log the agent couldn't
  touch. I ran a 30-day cut-down and deleted what didn't earn its keep. The
  order should have been identity, logging and approvals first, then agents.
- **My own audit found my own exposures:** an unauthenticated sandbox API with
  the Docker socket mounted, and a guest-writable file share on the memory
  store. I built both while moving fast and fixed both the day I found them. A
  read-only audit should come before every new service, not after a dozen of them.
