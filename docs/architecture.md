# Architecture: The Page Intent Protocol

This document describes what a genuinely AI-native application interface
would look like, surveys why every shipped attempt stops short of it, and
argues that the blocker is economic rather than technical — which is why
agent capability keeps arriving through invasive scraping instead, with
the security consequences analyzed in the rest of this repository.

## 1. Definitions

A **proactive personal agent** is software that continuously observes its
owner's information environment (messages, notifications, documents,
screen content), maintains long-lived context, and takes actions on the
owner's behalf without being invoked per task.

An **agent-facing application interface** is a surface through which the
agent consumes an application's functionality *as structured capability*,
rather than as pixels and view hierarchies intended for a human.

## 2. The Page Intent Protocol (reference design)

The design goal: **an application is driven by a single core, and every
page that core can render is also an addressable, machine-consumable
capability.** The agent may construct a request to any page and parse any
page's data, without the page ever being rendered.

A *page intent* is a tuple:

```
(app, page, verb, params) -> structured document
```

Requirements:

- **R1 — Addressability.** Every page has a stable, namespaced identifier.
  Anything a human can navigate to, an agent can address directly.
- **R2 — Structured documents.** A page intent resolves to a typed
  document (entities, fields, available verbs), not a render tree. Parsing
  is contract, not scraping.
- **R3 — Verbs.** Each document declares the actions valid in its state
  (reply, archive, approve, pay), with parameter schemas. Composition of
  verbs across apps replaces UI automation.
- **R4 — OS-mediated permission.** The operating system brokers every
  page-intent call: per-app, per-verb grants for the agent; no ambient
  authority. The permission layer is where the capability model in
  [capability-model.md](capability-model.md) attaches.
- **R5 — Provenance.** Every returned document carries signed provenance
  (issuing app, content sources, timestamps) so downstream consumers can
  apply trust tiers instead of treating all input as equivalent.

With R1–R5, "read everything I received today and draft the weekly
summary" is a set of typed calls, and "reply to the thread about delivery"
is a verb invocation — no screenshots, no accessibility trees, no
coordinate tapping.

## 3. Prior art, and where each stops

| System | What the agent gets | Why it stops short |
|---|---|---|
| HarmonyOS service cards / atomic services | A lightweight, install-free entry point into an app, surfaced by the OS | Cards are render fragments: a fixed, app-authored slice of UI. They display state; they do not expose the page graph or verbs behind it |
| Android App Actions / Slices | A handful of predefined intents the app donates to the system | Shallow by construction: a fixed vocabulary of built-in intents, app-selected, no arbitrary page addressing |
| iOS App Intents | Donated, schema-typed actions exposed to Shortcuts/Siri | Same ceiling: the app chooses a small set of verbs; pages as data are not addressable |
| Deep links / URL schemes | Navigation into a specific page | Transport for humans: resolves to a rendered page, not a structured document; no verbs, no permission model for agents |
| Accessibility services | The full surface of every app | Zero structure: a view hierarchy meant for assistive use, repurposed as an agent interface. Fragile, permission-bending, and the dominant technique in practice |
| MCP (Model Context Protocol) | Typed tools/resources/prompts, exactly the shape agents need | Server-side and opt-in per service; not an OS-mediated interface to local, sandboxed mobile apps. Nothing compels an app to offer its pages as tools |

The pattern: cooperative interfaces stop at whatever depth the app vendor
finds harmless, and full-depth access exists only through the invasive
channel.

## 4. The incentive analysis: why depth never ships

The protocol above is technically undemanding — every requirement has a
shipped analog somewhere in the table. It does not exist because no party
with the power to ship it benefits from it:

1. **Apps are paid on attention inside their own rendered surfaces.**
   Advertising impressions, engagement metrics, recommendation feedback
   loops, and in-app conversion all require the human to be *looking at
   the app's UI*. A protocol that lets an agent consume app functionality
   without rendering app UI destroys the metrics the app is monetized on.
   Rational apps implement exactly the shallow slice that drives
   engagement back into the app (a card, a notification action) and no
   more.

2. **Platform vendors can force shallowness, not depth.** An OS vendor
   with app-store leverage can compel a widget-level feature because it
   costs apps little and demos well. It cannot compel R1–R5, because that
   amounts to ordering developers to dismantle their own business model —
   and a platform that tried would simply lose its developers.

3. **Equilibrium: capability arrives invasively.** The demand for agent
   depth does not disappear; it is satisfied through the one channel that
   requires no app cooperation — accessibility APIs, OCR of rendered
   pixels, and UI automation. This is the architecture of the commercial
   agent phones now shipping, and it is maximally fragile (any UI change
   breaks it), permission-bending (accessibility grants are far broader
   than the task needs), and maximally exposed to manipulation (the agent
   trusts pixels that anyone can influence — see
   [threat-model.md](threat-model.md)).

The conclusion for builders is uncomfortable but clarifying: **for the
foreseeable market, any deep proactive agent will be built on invasive
capture.** Which means the security architecture for that pipeline is not
an optional hardening exercise — it is the load-bearing part of the
system. The remainder of this repository treats it as such.

## 5. Is this a utopia?

No — but the full argument deserves its own document. The mechanism has
precedent inside and outside Android, the dev work is small and
closed-source compatible, conformance is machine-certifiable, and the
incentive structure has already succeeded once at web scale. See
[adoption.md](adoption.md). What the reference design is still useful for,
regardless of adoption:

- As a **target for personal-scope systems**: for accounts and data the
  agent owner controls, structured providers (calendar, mail, files,
  notification APIs) can be wired behind the same page-intent shape,
  shrinking the scrape-only surface to the apps that refuse cooperation.
- As a **vocabulary for regulation/standards discussion**: R4 and R5 name
  precisely the properties (OS-brokered permission, signed provenance)
  that invasive channels cannot provide at any depth.
- As a **baseline for measurement**: the gap between "what the agent could
  do via PIP" and "what it must do via scraping" is a concrete way to
  quantify how much attack surface the market's incentive failure costs.
