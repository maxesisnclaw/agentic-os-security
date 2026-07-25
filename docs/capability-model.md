# Capability Model: Policy Enforcement Below the LLM

**The LLM proposes; the OS disposes.** Every guarantee in this document is
implemented outside the model's context window, where a policy decision
is deterministic and cannot be argued with in natural language.

## C1 — Provenance and tainting

Every captured item enters the agent's context wrapped with
machine-readable provenance: source app, lane, timestamp, and a trust
tier. Taint **propagates**: any tool call whose arguments derive from
tainted content is itself tainted. Derivation is tracked in the
dispatcher, not inferred from the prompt.

## C2 — Read/act asymmetry

- **Reads** of captured content are autonomous. Worst case of a bad read
  is a bad summary — cheap, visible, correctable.
- **Outward actions** (send, post, purchase, delete, approve) require one
  of:
  - **hardware-backed user confirmation** (an OS-level consent prompt the
    agent cannot synthesize or bypass), or
  - a **narrow auto-grant**: per-recipient, per-action allowlists that a
    tainted call can never satisfy (see C4). New recipients are never
    auto-granted.
- **Exfiltration-shaped calls are structurally blocked**: a call that
  combines a previously unseen recipient with body content derived from
  captured data is denied regardless of allowlists. This single rule
  removes the highest-impact class in the threat model.

## C3 — Deny-by-default zones

Designated sensitive apps, accounts, and directories **never enter any
capture lane**. The boundary is enforced at the capture layer — the
content does not exist anywhere in the agent's pipeline — rather than by
instructing the model to avoid thinking about it. A boundary the model
can see is a boundary it can be talked across.

## C4 — Tool-layer policy engine

All tool calls pass through a dispatcher that evaluates, in order:

1. taint of the call and its arguments (C1),
2. action class (read vs. outward, C2),
3. recipient/target allowlists,
4. the exfiltration-shape rule (C2),
5. rate limits and anomaly thresholds.

Denied calls are logged and surfaced to the owner. The dispatcher is small
enough to audit; it contains no model.

## C5 — Memory hygiene

Writes to long-term memory or notes whose content derives from tainted
material are flagged and excluded from anything eligible for future
system-prompt or instruction context. This closes the reflected-injection
loop (T4): attacker text may be *remembered as data*, but it can never be
promoted into *instructions the agent later follows*.

## C6 — Audit and kill switch

- Append-only action log: every tool call, its taint, the policy verdict,
  and (for confirmed actions) the confirmation record.
- A single-gesture halt that revokes all pending autonomy and queued
  actions. The halt is an OS facility, not a request to the model.

## Design note: the non-goal

This model does not attempt to make the LLM robust against injection.
Assume the model will eventually be fooled; the architecture's job is to
make *being fooled boring*: the fooled model still cannot send to a new
recipient, cannot move captured data outward, cannot promote attacker text
into future instructions, and every attempt is logged against a
deterministic policy verdict. Residual risk concentrates in the read path
(misleading summaries), where damage is visible and correctable — which is
the correct place for it to concentrate.
