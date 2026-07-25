# Adoption: How Existing Apps Get There

[architecture.md](architecture.md) defines the Page Intent Protocol and
explains why market incentives have kept anything like it from shipping.
That raises the obvious objection: *if the incentives are against it, how
is this not a utopia?*

Short answer: the mechanism is precedent-backed and the dev work is small;
what needed engineering was never the protocol — it is the **deal offered
to app developers**. This document is that engineering: an adoption path
that keeps apps closed-source, an automated certification that makes
compatibility machine-checkable, and an incentive structure that has
already worked once at web scale.

## 1. Precedents: the pattern ships whenever the deal is right

**Inside Android, the pattern is old and still expanding.** Android 1.0
shipped ContentProvider — contacts, calendar, and media exposed as
structured documents behind OS-mediated permissions. That is a page
intent in everything but name, restricted to a few blessed domains.
Recent additions keep proving the point: Health Connect (typed records,
granular per-record permissions) and AppSearch (schema'd documents
published into a system index) are domain-specific instances of R1–R4,
shipping today, adopted because regulation and interoperability made the
deal right.

**Outside Android, the incentive structure has already succeeded at
scale — under the name schema.org.** Closed-source websites add a small
amount of structured markup; machines consume their content without
"rendering" it; automated validators (Rich Results Test, Lighthouse)
grade conformance; and the reward is distribution — machines that
understand your content send traffic back to you. Adoption was massive,
and the reason matters: nobody was asked to open their source, expose
their internals, or surrender monetization. They were asked to *declare,
in a machine-readable way, what they already show humans*.

**The failure mode also has a precedent.** HarmonyOS service cards asked
developers for UI fragments competing for home-screen real estate — a
zero-sum surface, not a distribution deal — and the ecosystem's answer
was widget-depth integration and no further. The lesson generalizes:
developers implement exactly the depth that comes with a deal attached.

## 2. The adoption path: closed-source throughout, effort in days

Design rule: **an app is already PIP-shaped internally.** Its UI is a
thin renderer over structured data from its own backend. PIP never asks
for source code; it asks the app to declare a boundary it already has.

| Tier | Dev work | What the agent gets |
|---|---|---|
| **T0 — Free** | none | The OS aggregates what the app already ships: deep links, App Actions, accessibility semantics. Partial R1–R3 with no cooperation at all. This is the floor — even uncooperative apps are partially legible |
| **T1 — Manifest** | hours | A `pip.xml` declaring pages, mapping them to existing deep links, and naming published schemas (reusing existing vocabularies where they fit). Stable addressability (R1) + self-described structure (R2) |
| **T2 — Read documents** | days | A small SDK bridges the app's existing model layer to page-intent resolution: an incoming `(page, params)` call is served by the same internal call the UI would make, serialized per the declared schema. No new backend, no new data — the UI's own data, repackaged at the boundary |
| **T3 — Verbs** | per verb | Declared actions with OS-mediated confirmation (the consent layer of [capability-model.md](capability-model.md)). Adopted one verb at a time; monetization-critical flows may stay UI-only forever — the protocol does not force them open |

Every tier is closed-source compatible. What an app publishes is a
manifest and schemas — strictly less revealing than offering a public
REST API, which many of the same apps already do.

## 3. Automated certification

Because PIP is contractual, conformance is machine-checkable — which is
precisely what scraping can never be. You cannot certify "this app
scrapes well"; there is nothing to check against. You *can* certify a
declared interface.

**PIP-CTS** — a compatibility test suite in the mold of Android's CTS and
the Rich Results Test:

1. **Discovery** — read declared pages and verbs from the manifest.
2. **Schema validation** — call each page intent; validate returned
   documents against the declared schemas.
3. **Verb sandbox** — exercise each verb against a test account; verify
   postconditions and that confirmation gating cannot be skipped.
4. **Provenance** — verify document signatures and source attribution.
5. **Robustness** — malformed parameters must fail cleanly and never
   silently fall back to render-mode behavior.

Results are public certification levels — **L1 addressable, L2
structured, L3 actionable** — surfaced as a badge.

The distribution hook is the other half of the deal: the OS preferentially
surfaces certified apps in agent answers, and provenance-tagged answers
link *back into the app* through its declared page addresses. R1 is a
return path, not just an extraction path. Certification becomes the
agent-era equivalent of search-engine markup: small effort, machine
checked, repaid in distribution.

## 4. Why this clears the incentive bar

architecture.md §4 argues that apps will not dismantle attention-based
monetization. This deal does not ask them to:

- read tiers expose, coarsely, the same data the app already renders to
  any signed-in user;
- provenance links route the agent's user back into the app's own
  surfaces — the agent is a distribution channel, not a bypass;
- the app controls its own schema and decides what is legible;
- and the alternative is strictly worse for the app: uncertified apps do
  not become invisible to agents — they get **scraped**, with zero
  control over how their content is interpreted, zero attribution, and
  zero return path. PIP is the branch where the app keeps agency over its
  own agent-facing surface.

## 5. Honest residuals

- **Stewardship is a political cost, not a technical one.** Someone must
  run the protocol and the CTS — a platform vendor or a consortium — and
  Android's stewardship is fragmented.
- **Cold start is real but bounded.** Certifying the top few hundred apps
  covers the bulk of agent task volume; the long tail remains scraped,
  which the capability model already treats as the lowest trust tier.
- **Certification does not replace the security architecture.** It makes
  the *cooperative* surface trustworthy. Everything else — the scraped
  majority for the foreseeable future — is governed by
  [capability-model.md](capability-model.md).
