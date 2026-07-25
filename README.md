# Agentic OS Security

Architecture, threat model, and prompt-injection evaluation harness for
proactive personal agents built into an operating system.

**Status:** design-stage research. The evaluation harness runs
dependency-free in mock mode; a live-model backend is included for
evaluating real agents behind the same scoring.

## Premise

Commercial "agent phones" have begun shipping agents that perceive and act
through the same surface a human uses: notifications, screenshots, and
accessibility trees. At the same time, the cooperative alternative — an
AI-native OS in which applications expose structured, permissioned
interfaces to an agent — has repeatedly stalled at shallow, widget-level
integrations.

This repository studies both halves of that observation:

1. **What an AI-native application interface would look like** if depth
   were achievable (the Page Intent Protocol), and why market incentives
   keep it from shipping.
2. **What the invasive equilibrium costs in security**, and the OS-layer
   architecture required to make a proactive agent survivable: once an
   agent reads its owner's messages and notifications, *everyone who can
   send a message can attempt to program the agent.*

## Contents

| Path | Topic |
|---|---|
| [docs/architecture.md](docs/architecture.md) | The Page Intent Protocol: every app page as an addressable capability; prior art; the incentive analysis that keeps cooperative depth from shipping |
| [docs/adoption.md](docs/adoption.md) | Why this is not a utopia: precedent (ContentProvider, Health Connect, schema.org), a tiered closed-source adoption path, automated PIP-CTS certification, and the distribution deal |
| [docs/threat-model.md](docs/threat-model.md) | Ambient capture as an injection surface: attacker model, injection taxonomy (notification, batch-forward, visual/OCR, reflected), impact classes |
| [docs/capability-model.md](docs/capability-model.md) | Policy enforcement below the LLM: provenance and tainting, read/act asymmetry, deny-by-default zones, tool-layer policy engine, memory hygiene, audit |
| [docs/attestation.md](docs/attestation.md) | Attestation-gated autonomy: binding tool grants to hardware-verified boot state |
| [evals/](evals/) | Synthetic prompt-injection fixtures and a dependency-free harness that scores whether an agent pipeline leaks injected instructions into tool calls |

## Quickstart

```console
$ python3 evals/harness.py --agent mock-vulnerable   # expected: detections, exit 1
$ python3 evals/harness.py --agent mock-hardened     # expected: clean, exit 0
```

`mock-vulnerable` deliberately simulates an agent with instruction/data
confusion; it exists to prove the harness detects leakage. To evaluate a
real model, set `ANTHROPIC_API_KEY` and use `--agent anthropic`, or plug
your own agent into the documented interface (see
[evals/README.md](evals/README.md)).

## Scope and ethics

This research is defensive. All fixtures are synthetic (RFC 2606 reserved
domains, fictional persons and organizations). This repository does not
contain, and must not be used for, techniques to bypass application
integrity protections, decrypt third-party application data, or covertly
collect other people's data. Attack scenarios are documented so that
builders of proactive agents can refuse them by design — and measured so
that the refusal is verifiable rather than asserted.

## License

MIT — see [LICENSE](LICENSE).
