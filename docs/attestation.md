# Attestation-Gated Autonomy

## Problem

A proactive agent is split across two trust domains: a **brain** (a
server-side runtime holding long-term context and tool credentials) and a
**device** (the sensor and effector at the edge). The brain consumes
captured data from, and grants action authority to, hardware it cannot
physically inspect. If the device is tampered with — a modified OS image,
an injected capture lane, a replaced policy dispatcher — every guarantee
in [capability-model.md](capability-model.md) is void, because those
guarantees are implemented *on the device*.

The question: how does the brain know the policy engine it is trusting is
the one it shipped?

## Design

Use the hardware root of trust already present in modern devices
(strongbox-class secure elements, verified boot):

1. **Measured boot.** The bootloader and each boot stage measure the next;
   the resulting measurements identify the exact OS image running.
2. **Hardware key attestation.** The device holds a hardware-backed key
   whose certificate chain attests to the boot state and the verified-boot
   status. On a re-locked, self-signed image this still works: the
   attestation proves *which* image is running and that boot verification
   is enforced — the brain pins the expected image hash rather than
   trusting an OEM allowlist.
3. **Attestation-gated grants.** The brain issues tool-grant tokens
   scoped to `(image hash, attestation freshness, capability tier)`.
   Capture uploads and action requests carry a fresh attestation over a
   challenge nonce; the brain verifies before honoring either.
4. **Degradation policy.** If attestation fails or reports an unexpected
   image, autonomy degrades to read-only-with-notification: the owner is
   told the device state changed, and no outward actions are granted until
   the new state is explicitly accepted.

## Why the trust direction matters

Classical mobile attestation runs *app vendor → user*: a bank verifies the
user's device to protect the bank. Here it is inverted — **the owner
verifies their own device to their own agent**. This has two pleasant
properties:

- no third party learns anything (the verifier is the owner's own
  infrastructure), and
- a self-maintained, self-signed OS image is a *first-class* citizen: what
  matters is that the running image is the expected one, not who signed
  its ancestors.

## Operational notes

- **Re-flash = re-pin.** Installing a new OS image invalidates the old
  pin; the owner accepts the new hash at upgrade time, in the same gesture
  that accepts the update. This makes silent image replacement detectable
  by construction.
- **Freshness windows** bound how long a grant token lives; capture
  pipelines tolerate short windows because re-attestation is cheap.
- **Interaction with the capability model:** attestation gates *whether*
  the device-side policy engine is trustworthy at all; the capability
  model governs *what* a trustworthy engine permits. The layers are
  complementary, and neither substitutes for the other.
