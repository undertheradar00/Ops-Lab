# The privacy boundary: what a cloud model is allowed to see

The lab runs local models first and escalates to a cloud model only when the
local one isn't good enough. That makes the escalation the most important
boundary in the system. It's the one place data leaves my hardware.

---

## 1. Local first, cloud by exception

```
message ─► deterministic rules ─► local router model ─► specialist agent
                                                            │
                                     needs deeper reasoning? │
                                                            ▼
                                   sanitize ─► leak guard ─► cloud gateway
```

- **Deterministic rules run before any model.** Predictable commands
  (capture, log a payment, help) are matched by anchored patterns and never
  touch an LLM. That's cheaper and faster, and the input can't redirect those
  routes.
- **Routing and classification stay local** on a GPU desktop. The local model
  names stay local too.
- **Cloud is a deliberate escalation** through one gateway, so there's one
  place to log, rate-limit, and swap providers. Model choice is a policy table
  (task type × sensitivity → model), not hardcoded.

## 2. Three context tiers

Every prompt is built at one of three tiers, chosen by **where the prompt is going**:

| Tier | Contents | Allowed destination |
| --- | --- | --- |
| `router` | A few lines: the label list and nothing sensitive | Local router model |
| `external` | Identity, goals and domain notes, read from markdown files written to be safe to share | Cloud models |
| `local` | `external` plus internal topology (hosts, addresses, container IDs) | LAN models only |

The external context is read from files at call time instead of living in a
hardcoded string. An older hardcoded version had silently drifted months out
of date. Files that both the human and the agent read stay current.

## 3. Sanitization: three layers, cheapest first

1. **Deterministic redaction.** Regexes strip emails, phone numbers, account
   numbers, addresses, and other known patterns.
2. **Local-model check.** A local classifier scores what's left (0–1) and
   names suspicious spans. Above a threshold, those spans are masked and the
   text is checked again.
3. **Leak guard (hard fail).** Before anything is sent, the payload is
   scanned for any internal topology marker: host names, addresses,
   container IDs, local model names. One match **raises an exception and
   nothing is sent**. The marker list comes from the same constants the
   topology config uses, so they can't drift apart.

Tests assert that the `external` tier never contains internal markers, even
when a source file has them hidden in comments.

## 4. Where it falls short (honest)

- **Layer 2 fails open.** If the text is *still* flagged after two masking
  passes, it's sent anyway with a warning stamped on the reply. If the local
  model is unreachable, the check reports "high risk" but has no spans to
  mask, so the text also goes out with only a warning. Fixing that means a
  hard stop or an approval prompt when the text is still flagged. That's the
  correct behavior and it isn't built yet.
- **The guard covers topology, not people.** It hard-fails on internal
  hostnames, but personal data relies on layers 1–2. That's regex plus a
  small model, which is best effort, not a guarantee.
- **The guard's own tests are weak.** The "guard fires" tests catch the
  same exception type that their fallback `assert False` raises, so they would
  pass even if the guard did nothing. The fix is to use `pytest.raises` with the
  specific error.
- **A "general" mode** skips the identity context for open research
  questions. It still goes through sanitization and the leak guard, but it's
  one more path to keep an eye on.

## 5. Enterprise equivalent

| Lab | Enterprise |
| --- | --- |
| Context tiers by destination | Data classification labels (Public / Internal / Confidential) |
| Deterministic redaction + model check | DLP policies (pattern + ML classifiers) |
| Hard-fail leak guard | Block-on-match DLP rule, not audit-only |
| Single cloud gateway with a model policy | Approved AI gateway / CASB for sanctioned AI apps |
| Fail-open on uncertain sanitization | The thing an auditor would flag first |
