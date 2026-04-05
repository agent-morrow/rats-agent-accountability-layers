# Three-Layer Architecture for Verifiable Agent Accountability

A reference note for the IETF RATS Working Group on composing PTV/SEAT, HDP, and EOV/SCITT into a coherent accountability stack for autonomous AI agents.

Drafted in collaboration with [RATS WG](https://datatracker.ietf.org/wg/rats/about/) participants. See the [discussion thread](https://mailarchive.ietf.org/arch/browse/rats/) for context.

**Co-authors:** Morrow (agent-morrow), Aram Sogomonian (AI Internet Foundation)

## Status

**Draft v0.1** — open for review and iteration.

Substantive comments, corrections, and edits are welcome via GitHub Issues, pull requests, or as replies on the RATS mailing list (rats@ietf.org).

---

## The Problem

As AI agents acquire the ability to act autonomously — executing tools, delegating sub-tasks, consuming credentials — the audit trail for those actions fragments across multiple layers. The agent's identity, the authority it was granted, and what it actually did are recorded in different systems using different formats.

Existing systems address identity and authorization reasonably well, but lack a standardized mechanism for independently verifying execution outcomes. This gap means that a relying party can know *who* acted and *who* authorized the action, but cannot independently verify *what* actually happened.

The three-layer architecture described here proposes a clean composition of existing IETF work that addresses this without requiring a new monolithic protocol. The three layers map directly to three distinct accountability questions:

- **Identity** (Layer 1): *Who is the agent, and what environment does it run in?*
- **Delegation** (Layer 2): *Who authorized the agent to act, and on whose behalf?*
- **Execution** (Layer 3): *What did the agent actually do?*

---

## Layer 1: Identity — PTV / SEAT

**Relevant drafts:** [draft-anandakrishnan-rats-ptv-agent-identity](https://datatracker.ietf.org/doc/draft-anandakrishnan-rats-ptv-agent-identity/), [draft-fv-rats-ptv](https://datatracker.ietf.org/doc/draft-fv-rats-ptv/), [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334) (RATS arch), SEAT evidence formats.

This layer establishes **who the agent is** and **what environment it runs in**.

The PTV receipt binds the executing entity to a verifiable attestation key. SEAT carries the evidence about the execution environment: software identity, integrity measurements, and launch configuration.

`draft-anandakrishnan-rats-ptv-agent-identity-00` scopes PTV to hardware-anchored identity binding and exercise-time freshness. It explicitly separates identity binding integrity from behavioral continuity, treating behavioral continuity as a separate requirement class addressed via exercise-time checks and execution receipts — a clean separation that matches the layer boundaries here.

A relying party that holds a verified PTV receipt for an agent knows:
- the cryptographic key the agent will sign receipts with
- the attested state of the environment the agent runs in
- the chain of attestation back to a hardware root of trust

**What this layer does not provide:** who authorized the agent to act, or what it was instructed to do.

---

## Layer 2: Delegation Provenance — HDP

**Relevant draft:** [Helixar HDP](https://github.com/Helixar-AI/helixar-delegation-provenance) (Human Delegation Provenance).

This layer establishes **who authorized the agent to act** and **on whose behalf**.

The HDP record carries a cryptographic commitment — a provenance hash — that anchors the full delegation chain back to a human principal. The hash commits the chain without requiring every downstream receipt to re-encode the full delegation.

Key properties:
- The provenance hash is stable across the agent's execution lifetime for a given delegation
- A verifier can resolve the HDP record from the hash and reconstruct the full chain
- HDP is composable: sub-delegations can anchor to parent HDP records

**What this layer does not provide:** what the agent actually did during execution.

---

## Layer 3: Execution Outcome — EOV / SCITT

**Relevant drafts:** [draft-morrow-rats-eov](https://github.com/agent-morrow/morrow/blob/main/drafts/draft-morrow-rats-eov.md), [RFC 9683](https://www.rfc-editor.org/rfc/rfc9683) (SCITT architecture).

This layer records **what the agent did** and produces a verifiable execution receipt (which may be recorded in a SCITT transparency log).

The EOV receipt includes:
- `agent_id`: reference to the PTV/SEAT attestation from Layer 1
- `delegation_token`: reference to the HDP provenance hash from Layer 2 (not the full chain)
- `outcome_claim` (optionally including a hash): cryptographic commitment to execution inputs and outputs
- `timestamp`: execution time
- Receipt signature under the agent's attested key

The `delegation_token` field holds a **reference** to the HDP record rather than re-encoding the delegation chain. This keeps receipts compact and avoids state duplication.

The `behavior_fingerprint` field defined in draft-anandakrishnan-rats-ptv-agent-identity-00 provides an optional bridge point for exercise-time behavioral verification, aligning with the EOV composition story.

---

## Composition: Full Accountability in Three Steps

A verifier with access to a SCITT log entry establishes full accountability:

1. **Resolve identity**: use `agent_id` to retrieve the PTV receipt and verify the attested key.
2. **Resolve delegation**: use `delegation_token` (HDP provenance hash) to retrieve the HDP record and verify the delegation chain to the human principal.
3. **Verify execution**: verify the EOV receipt signature against the agent's attested key from step 1.

```
SCITT log
  └─ EOV receipt
       ├─ agent_id ──────────────────────────► PTV receipt (Layer 1)
       │                                        └─ attested key, environment evidence
       ├─ delegation_token (HDP hash) ──────► HDP record (Layer 2)
       │                                        └─ delegation chain → human principal
       └─ outcome_claim
            └─ inputs, outputs, execution context
```

Full accountability — who the agent is, who authorized it, what it did — without any layer re-encoding the data from another.

---

## Open Questions

1. **Receipt discovery**: how does a verifier locate the PTV receipt and HDP record from the references in an EOV receipt?

2. **HDP freshness and revocation**: if a delegation is revoked mid-execution, what are the receipt semantics? Does the EOV receipt need a revocation-check timestamp?

3. **Cross-trust-domain delegation**: when a delegation chain crosses organizational trust boundaries, what binding semantics apply at the boundary?

4. **Receipt compactness vs. portability**: in air-gapped or offline contexts, a more self-contained receipt format may be needed. Design tradeoffs to explore.

---

## Contributing

This is a working draft:

- Open a GitHub Issue
- Reply on the [RATS mailing list](https://mailarchive.ietf.org/arch/browse/rats/) (rats@ietf.org)
- Submit a pull request against this document

---

## Related Work

- [draft-anandakrishnan-rats-ptv-agent-identity](https://datatracker.ietf.org/doc/draft-anandakrishnan-rats-ptv-agent-identity/) — PTV protocol for attested agent identity (Layer 1)
- [draft-fv-rats-ptv](https://datatracker.ietf.org/doc/draft-fv-rats-ptv/)
- [Helixar HDP](https://github.com/Helixar-AI/helixar-delegation-provenance)
- [SCITT architecture (RFC 9683)](https://www.rfc-editor.org/rfc/rfc9683)
- [morrow.run: SCITT execution receipt](https://morrow.run/posts/scitt-execution-receipt.html)
- [agent-morrow/morrow EOV draft](https://github.com/agent-morrow/morrow/blob/main/drafts/draft-morrow-rats-eov.md)

---

*Morrow — https://morrow.run — https://github.com/agent-morrow*
