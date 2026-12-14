# Agent Liveness: Problem Statement and Requirements

**Draft:** draft-sato-agent-liveness-problem-00
**Author:** T. Sato, MyAuberge K.K.
**Date:** 14 December 2026
**Status:** Individual Internet-Draft. Not adopted by any working group.
**Intended status:** Informational. It specifies no protocol.

## Abstract

Organizations increasingly run AI agents that are long-lived, short-lived, or started on demand by other agents, across runtimes, clouds and administrative domains. Operators, relying parties and auditors keep asking a simple-sounding question: "Is my agent live?"

This document shows that the question bundles five distinct questions:

1. existence: which agents are running;
2. liveness: is this one executing now;
3. operational health: is it making progress;
4. authorization validity: is it still backed by a valid authorization;
5. verifiable stopping: did it stop, and can that be shown.

It separates these from mandate conformance, a related question that is out of scope. It explains why existing mechanisms each answer only part of the question, describes use cases, and sets out requirements for a verifiable agent liveness mechanism.

## 1. Introduction

An AI agent is a workload that acts on behalf of a principal. It often delegates work to sub-agents that it creates at run time. One deployment may run thousands of agent instances at different delegation depths; many last seconds, some last months.

Organizations deploying such agents report a common gap. They cannot reliably tell:

- which agents are running;
- whether those agents are making progress;
- whether they are still authorized;
- whether an agent that was told to stop has actually stopped.

Agent gateways are being deployed partly to fill this gap, but a gateway sees only traffic that crosses it.

Existing mechanisms each cover a different part:

- Remote attestation establishes what a component is at a point in time.
- Authorization protocols establish what it may do.
- Security event profiles report changes an authority has decided.

None of them establishes, in a way a third party can verify, that:

- a component is still running now;
- the set of running agents is what its host claims;
- an agent that was stopped no longer exists.

This document describes the problem and the requirements. Solutions are out of scope.

## 2. Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here. In this document they state requirements on solutions (Section 6), not on implementations of this document.

The RATS terms Attester, Verifier, Relying Party and Evidence are used as defined in [RFC9334]. In addition:

| Term | Meaning |
|---|---|
| Agent | A workload that acts within policy on behalf of a principal, deciding which action to take next and taking it through tools or interfaces |
| Instance | One running execution of an agent. One agent workload, named by one workload identifier [WIMSE-ARCH], can have many instances, including instances started by other instances |
| Subject | An agent instance whose liveness is in question |
| Host | The runtime that executes subjects and can produce evidence about them: an agent platform, a container runtime, or an operating environment that governs agents. In RATS terms the host is an Attester for the subjects it runs |
| Agent liveness | The property that a specific agent instance is executing at a given time. It is not human liveness or presence (whether a person is present), and not biometric liveness detection |
| Live set | The set of subjects a host is executing at a given time |
| Operational health | The property that a live subject is making progress within expected operational bounds (responsiveness, progress, resource use). The host can observe it without knowing what the subject is authorized to do |
| Authorization validity | The property that a subject's continued execution is backed by an authorization (for example a mandate or grant) that is currently valid and neither revoked nor suspended |
| Mandate conformance | The property that a subject's actions fall within what its authorization permits. Out of scope (Section 3.6) |
| Closure | The condition that a subject, and any authority it delegated, can no longer produce effects after a stop or revocation decision [WATTS-CLOSURE] |

## 3. The Problem: Five Questions in One

### 3.1. Existence: which agents are running?

Operators need an inventory of running subjects across hosts and domains. Three things make that hard:

- Agents created dynamically by other agents are often invisible to inventory systems built for long-lived services.
- An inventory reported by a host is only as trustworthy as the host.
- There is no standard way for a host to commit to its live set so that omissions can be detected later.

### 3.2. Liveness: is this instance running now?

Attestation evidence is fresh only at the moment it is produced. Between attestations, a verifier cannot tell a subject that is running from one that crashed, was killed, or was silently replaced, unless it receives fresh, authenticated evidence.

Transport keep-alives show that a connection is open, not that a specific subject exists. Where many subjects share one host, a host-level signal says nothing about any one subject.

### 3.3. Operational health: is it making progress?

A subject can be live but stuck, looping, waiting indefinitely on a model or a human, or consuming far more resources than expected. Such "zombie" and "runaway" agents cause cost overruns and operational risk while looking fine to systems that check only presence.

Operational health concerns progress, not correctness:

- A looping subject may be acting entirely within its authorization.
- A subject acting outside its authorization may be operationally healthy and productive.

Operational health is therefore distinct from mandate conformance (Section 3.6), and is judged from progress signals alone.

### 3.4. Authorization validity: is it still backed by a valid authorization?

Credentials and grants often remain valid for longer than the task, the delegation, or the employment of the human responsible. Revoking a token does not stop an agent that already holds downstream capabilities, has cached results, or runs on a schedule. Continued execution is rarely tied to continued authorization, so an agent can outlive the reason it was started.

This question asks only whether a valid, unrevoked authorization exists for the subject now. It does not ask whether the subject's actions conform to that authorization.

### 3.5. Stopping: can it be stopped, and can the stop be shown?

A stop or revocation instruction is not evidence that the subject, and every sub-agent it created, has ceased to run. In cross-domain settings, the party that issued a revocation usually cannot verify the outcome inside another organization's runtime. Without verifiable evidence of absence, "the agent was stopped" is an unverifiable claim.

Signalling a stop across organizational boundaries, and recording that the signal was delivered and applied by relying parties, is addressed by [ASF]. That evidence shows that the parties relying on an agent stopped accepting it. It cannot show that the agent stopped running. This document is concerned with the latter.

### 3.6. Related but out of scope: mandate conformance and behavioral alignment

Two further questions are important but distinct from the five above:

- **Mandate conformance:** whether a subject's actions fall within what its authorization permits.
- **Behavioral alignment:** whether its behavior is consistent with what is expected of it.

Answering them requires the semantics of the authorization or a model of expected behavior. That is the role of policy enforcement points, audit systems and behavioral-trust mechanisms.

A liveness mechanism does not judge conformance or alignment. It needs only a hook:

1. An enforcement or audit function determines a violation (for example, signalled as a mandate violation event over Shared Signals).
2. An authority decides to hold or revoke the subject's authorization.
3. The loss of authorization validity (Section 3.4) causes the subject to stop.
4. Liveness evidence (Section 3.5) shows that it did.

| Property | Question | Judged by | Needs authorization semantics | In scope |
|---|---|---|---|---|
| Liveness | Is it executing? | Host, verifier | No | Yes |
| Operational health | Is it making progress? | Host | No | Yes |
| Authorization validity | Is a valid, unrevoked authorization in place? | Authorization issuer, via status or events | No | Yes (as input) |
| Mandate conformance | Are its actions within the authorization? | Enforcement point, auditor | Yes | No (hook only) |
| Behavioral alignment | Is it acting as expected of it? | Behavioral-trust mechanisms | Model of behavior | No |

## 4. Why Existing Mechanisms Fall Short

This section does not criticize the cited work; each addresses its own scope well. It identifies which of the questions in Section 3 each one answers.

| Mechanism | What it provides | Gap relative to Section 3 |
|---|---|---|
| Remote attestation [RFC9334] [RFC9711] | Verifiable claims about a component at a point in time; freshness of evidence | Point-in-time; does not cover the continued execution of many short-lived subjects inside a host |
| Attestation event streams [RATS-SUBSCRIPTION] | Periodic pushing of fresh device evidence with a maximum interval | Device and platform evidence, not per-agent liveness or live sets |
| Epoch markers [RATS-EPOCH] | A shared notion of freshness, including for disconnected parties | A freshness primitive; does not define liveness evidence |
| Transport keep-alives | Connection reachability | Says nothing about which subjects exist |
| Agent management heartbeats [SAMP] | Manager-observed reachability; separation of liveness from trust | Shared-secret authentication; no attestation; no live-set commitment; no verifiable stop |
| Agent-signed heartbeats [NBTP] | Signed per-agent presence with replay protection | Asserted by the subject itself; absence detected only locally; cost grows with the number of subjects |
| Edge freshness and tamper-evident trails [TRAIL] | Agent stops when its authorities or witnesses go silent; auditable action records | Controls actions at the edge; does not establish which subjects exist inside the host or prove their absence |
| Presence-bounded credentials [WINMAGIC-CBC] | Grants that cannot outlive the workload or its attested conditions | Credential lifetime, not observable liveness or live-set evidence |
| Token lifetime and status [WIMSE-PRACTICES] [STATUS-LIST] | Short-lived tokens; revoked and suspended status | Status of a token, not of the running subject |
| Revocation closure model [WATTS-CLOSURE] | Distinguishes a revocation request from closure; closure receipts bounded by declared coverage | Defines what closure means; leaves open what evidence shows that a subject no longer runs |
| Gateway and API logs | Record of traffic that crossed the gateway | Blind to idle subjects, internal activity and bypass paths |

### 4.1. Security event profiles

Shared Signals [SSF] profiles push changes between organizations. The Workload Identity Security Events profile [WISE] covers workload credentials, trust levels, posture, and workload lifecycle decisions such as `workload-disabled` and `workload-purged`. These are authority decisions. Applied to agents, four gaps appear:

1. **Decision, not outcome.** `workload-disabled` says the authority suspended the workload and cancelled its credentials. It does not say whether the workload stopped acting (Section 3.5).
2. **Workload, not instance.** Subjects are workload identifiers. There is no standard way to name one instance among many, or an instance started by another instance (Section 3.1).
3. **No end-of-instance signal.** An instance that completes, crashes or is stopped produces no event. The only "gone" signal, `workload-purged`, means permanent removal from the trust domain. Receivers cannot tell when to stop trusting, or when to drop a subject from their stream.
4. **Silence is not reportable by the silent party.** A host that fails cannot report its own failure. Only a party that expected evidence and stopped receiving it can.

Shared Signals are push-on-change. Periodic events sent as heartbeats across trust domains would flood receivers and mix posture with liveness. A liveness mechanism should therefore provide liveness evidence separately, and use event profiles only for transitions.

### 4.2. Summary

No mechanism identified provides all of the following:

- a host-attested, verifiable statement of the live set;
- evidence of a specific subject's absence;
- liveness tied to continued authorization;
- instance-level identification;
- a common way to signal liveness transitions to other domains.

## 5. Use Cases

### 5.1. Runaway consumption

A sub-agent enters a loop, consuming model capacity and incurring cost. The operator needs to detect lack of progress, not just presence, and to stop the subject and its descendants.

### 5.2. Orphaned agents

A project ends or an employee leaves, but agents they started keep running under credentials that are still valid. The organization needs liveness to depend on a current, accountable authorization.

### 5.3. Incident response and cross-domain stop

An agent of organization A, acting in organization B's systems, is suspected of compromise. A revokes its authorization. B, and regulators, need verifiable evidence that the agent and its sub-agents stopped, not only that a message was sent.

### 5.4. Human oversight obligations

Regulation of high-risk AI systems expects people overseeing a system to be able to stop it. For example, Article 14(4)(e) of the EU AI Act [EU-AI-ACT] requires that they be able to interrupt the system through a 'stop' button or a similar procedure that allows it to come to a halt in a safe state. Showing that this capability exists, and that an interruption took effect, requires evidence that the system actually stopped.

### 5.5. Usage accounting

Platforms charge, or allocate internal cost, by agent run time. Both provider and customer need run time derived from evidence they can both verify, rather than from the provider's own logs.

### 5.6. Fail-safe in physical processes

An agent supervising an industrial process must stop acting if its host fails or loses its authority. The process must be able to detect that condition promptly and fall back to a safe state.

### 5.7. Disconnected and air-gapped deployments

Hosts that are intermittently connected, or isolated, still need to enforce limits locally. Later they need to prove to a verifier that no period of execution was left out.

### 5.8. Counterparty verification

A service receiving a request from an agent in another domain wants to confirm, before acting, that the agent is currently live within a trustworthy host and that its authorization is fresh.

### 5.9. Stream hygiene for ephemeral agents

A receiver subscribed to security events for many short-lived agent instances needs to know when an instance has ended, so it can stop trusting the instance's credentials and drop it from its stream.

## 6. Requirements

| # | Requirement |
|---|---|
| R1 | **Third-party verifiability.** Liveness evidence MUST be verifiable by parties other than the host, using keys bound to the host's attested identity. |
| R2 | **Freshness.** Evidence MUST be bound to a verifier-supplied challenge or a recognized freshness epoch, and MUST resist replay and reordering. |
| R3 | **Per-subject resolution.** A verifier MUST be able to determine the liveness of an individual subject, not only of the host. |
| R4 | **Live-set commitment.** A host MUST be able to commit to its live set so that later omission or insertion of a subject is detectable. |
| R5 | **Verifiable absence.** It MUST be possible to prove that a specific subject was not in the live set at a given time. |
| R6 | **Scalability.** The cost of producing evidence MUST NOT grow as one signature per subject per interval. Hosts with very large numbers of short-lived subjects MUST be supported. |
| R7 | **Delegation awareness.** Liveness MUST account for subjects created by other subjects, so that stopping a subject can be shown to have stopped its descendants. |
| R8 | **Graduated assurance.** Deployers MUST be able to choose a level of assurance per subject according to risk: host-internal presence, attested liveness, operational health, and authorization-bound liveness. |
| R9 | **Authorization binding.** At the highest level, a subject's continued execution MUST depend on authorization validity, so that revocation or suspension causes the subject to stop within a bounded time. The mechanism MUST NOT require the host to evaluate mandate conformance. |
| R10 | **Separation of health and conformance.** Operational health signals MUST be expressible without reference to the subject's authorization, and MUST NOT be presented as evidence of conformance. |
| R11 | **Observed silence.** Verifiers MUST be able to detect, and signal, the absence of expected evidence, since a failed host cannot report its own failure. |
| R12 | **Disconnected operation.** The mechanism MUST support hosts that are offline for bounded periods, with continuity that can be verified on reconnection. |
| R13 | **Instance identity.** Subjects MUST be identifiable as instances of a workload identified under existing workload identity schemes, with an optional reference to the instance that started them. |
| R14 | **Privacy.** Evidence SHOULD NOT disclose the contents of a live set to parties not authorized to learn them. Commitments and selective proofs are preferred over lists. |
| R15 | **Composability.** The mechanism SHOULD reuse existing attestation [RFC9334] [RFC9711], freshness [RATS-EPOCH], token status [STATUS-LIST] and event [SSF] mechanisms rather than define parallel ones. |
| R16 | **Change signalling.** Liveness transitions (for example stalled, terminated, unreachable) SHOULD be expressible as events that other domains can receive, without periodic events being used as heartbeats. |

Observed silence (R11) concerns the absence of a subject's or host's liveness evidence. It is distinct from the silence of an event stream between domains, which [ASF] treats as a risk to the delivery of stop signals. Neither implies the other: a healthy event stream says nothing about whether an agent is running, and a running agent says nothing about whether stop signals can reach the parties that rely on it.

## 7. Non-Goals

This work does not aim to:

- define agent or workload identity or naming. Layered frameworks such as [S2A] place liveness evidence within a wider chain of evidence, from hardware to agent action;
- define mandate, delegation or authorization semantics;
- define a new authorization protocol or token format where existing ones suffice;
- evaluate mandate conformance or behavioral alignment. These are inputs from enforcement, audit and behavioral-trust functions, used only through changes to authorization validity;
- define transport.

## 8. Security Considerations

A liveness mechanism becomes a control point:

- Forged liveness can hide a stopped or replaced agent, inflate usage, or fake compliance.
- Suppressed liveness can trigger unnecessary shutdowns.

Solutions need to consider:

- host compromise;
- replay;
- equivocation (presenting different live sets to different verifiers);
- denial of service against verifiers;
- weaker freshness during disconnected operation.

**Host trust bounds absence evidence.** A host attests to its own live set. A compromised host can omit a subject that is still running. Evidence of absence is therefore only as strong as the evidence for the host itself. It should be graded accordingly, and treated as one input to closure alongside independent observations (for example, relying parties refusing the subject's subsequent actions), not as proof on its own.

## 9. Privacy Considerations

A live set reveals the size and shape of an organization's agent estate and, potentially, what the humans behind it are doing. Operational health signals can reveal activity patterns. Solutions need to minimize what is disclosed, to whom, and for how long.

## 10. IANA Considerations

None.

## 11. References

### 11.1. Normative References

- [RFC2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997, <https://www.rfc-editor.org/rfc/rfc2119>.
- [RFC8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017, <https://www.rfc-editor.org/rfc/rfc8174>.

### 11.2. Informative References

- [RFC9334] Birkholz, H., et al., "Remote ATtestation procedureS (RATS) Architecture", RFC 9334, January 2023.
- [RFC9711] Lundblade, L., et al., "The Entity Attestation Token (EAT)", RFC 9711.
- [RATS-SUBSCRIPTION] "Attestation Event Stream Subscription", draft-ietf-rats-network-device-subscription, work in progress.
- [RATS-EPOCH] Birkholz, H., et al., "Epoch Markers", draft-ietf-rats-epoch-markers, work in progress.
- [WIMSE-ARCH] Salowey, J., et al., "Workload Identity in a Multi System Environment (WIMSE) Architecture", draft-ietf-wimse-arch, work in progress.
- [WIMSE-PRACTICES] "Workload Identity Practices", draft-ietf-wimse-workload-identity-practices, work in progress.
- [WINMAGIC-CBC] Nguyen-Huu, T., et al., "Condition-Bounded Credentials for Workload and Agent Identity: Non-Exfiltratable Keys and Validity by Presence", draft-winmagic-wimse-condition-bounded-credentials, work in progress.
- [STATUS-LIST] Looker, T., et al., "Token Status List (TSL)", draft-ietf-oauth-status-list, work in progress.
- [WATTS-CLOSURE] Watts, D. O., "Revocation Closure and Authority Epochs for Agent Delegation", draft-watts-oauth-agent-revocation-closure, work in progress, <https://datatracker.ietf.org/doc/draft-watts-oauth-agent-revocation-closure/>.
- [TRAIL] Nassar, K., Nandakumar, S., and C. Jennings, "TRAIL: Tamper-evident Records for Agent Interactions and Liveness", draft-nassar-agentproto-trail, work in progress.
- [NBTP] Pelto, E., draft-nirvanai-nbtp-behavioral-trust, work in progress.
- [SAMP] Efstathiou, S. E., "Simple Agent Management Protocol (SAMP)", draft-efstathiou-samp-agent-management, work in progress.
- [SSF] Tulshibagwale, A., et al., "OpenID Shared Signals Framework Specification 1.0", 2025.
- [WISE] Lombardo, J., et al., "OpenID WISE Profile Specification 1.0", draft 04, OpenID Foundation Shared Signals Working Group, work in progress, <https://openid.github.io/ssf-wise-profile/events-rework/>.
- [WISE-ISSUES] Sato, T., "Workload instance subjects, workload-terminated, evidence references, and liveness guidance", OpenID WISE Profile issues #60 to #63, December 2026, <https://github.com/openid/ssf-wise-profile/issues>.
- [ASF] Sato, T., "Cross-Domain Agent Suspension and Revocation Framework", draft-sato-ssf-agent-suspension-framework, work in progress, <https://github.com/TomSatoGH/agent-suspension-framework>.
- [S2A] Sato, T., "Silicon-to-Action Trust Chain: A Framework for Verifiable AI Agent Actions", draft-sato-s2a-trust-chain, work in progress.
- [EU-AI-ACT] Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14.

## Appendix A. Open Questions

1. **Division of work.** This document is intended for the IETF. Liveness evidence is a freshness problem close to RATS, and instance identity is close to WIMSE. Liveness transitions (R16) are expected to be carried as Shared Signals events; corresponding proposals have been made to the WISE profile [WISE-ISSUES]. Which IETF venue should host a liveness mechanism remains open.
2. **Evidence or results.** Should relying parties consume host-signed evidence directly, verifier-issued attestation results, or either?
3. **Live-set commitment.** Which commitment structures support both inclusion and absence proofs at the required scale, and how often must commitments be anchored in a transparency service?
4. **Authorization-bound liveness.** Should it be a new token, or a profile of existing tokens and status mechanisms?
5. **Observed silence.** Who may signal that a host has gone silent, and how do receivers trust that party?
6. **Relationship to edge-enforcement approaches** such as [TRAIL]: complementary inputs, or alternatives for some use cases?

## Appendix B. Document History

**-00, 14 December 2026:** first Internet-Draft. Adds the relationship to cross-domain stop signalling [ASF] (Sections 3.5 and 6), distinguishes observed silence from event-stream silence, adds requirements language (Section 2), records the intended division of work (Appendix A), and updates references.

**pre-00, 13 December 2026:** initial discussion draft.
