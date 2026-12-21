# Agent Liveness: Problem Statement and Requirements

**Draft:** draft-sato-agent-liveness-problem-00
**Author:** T. Sato, MyAuberge K.K.
**Date:** 21 December 2026
**Status:** Individual Internet-Draft. Not adopted by any working group.
**Intended status:** Informational. It specifies no protocol.

## Abstract

Organizations run AI agents that start other agents, last from seconds to months, and act across administrative domains. Operators, relying parties and auditors keep asking a simple-sounding question: "Is the agent live?"

This document separates three questions that attestation evidence could answer, but today does not:

1. existence: which agents is this host running;
2. liveness: is this agent instance running now;
3. stopping: did an agent that was told to stop, and everything it started, actually stop.

It explains what existing mechanisms contribute and where they leave gaps, describes use cases, and sets out requirements for evidence that a third party can verify. How an agent is authorized, how a stop is ordered, and whether an agent behaves as it should are related questions that belong elsewhere.

## 1. Introduction

An AI agent is a workload that acts on behalf of a principal. It often delegates work to other agents that it creates at run time. One deployment may run thousands of agent instances, many of them for only a few seconds.

Existing mechanisms each tell part of the story:

- Remote attestation shows what a component is when the evidence is produced.
- Authorization protocols establish what it may do.
- Security events report changes that an authority has decided.
- Gateways and enforcement points see the traffic that crosses them.

None of them shows, in a way that a third party can verify, that an agent instance is running now, that a host's account of what it runs is complete, or that an agent that was stopped is gone.

A neighbouring gap is already on record. [RFC9683], on the integrity of network devices, places continuous, in-memory run-time attestation out of its scope. That concerns whether running software is still intact. This document concerns something simpler that is also missing: whether a particular agent is still running at all.

The problem is not unique to AI agents. It applies to any short-lived workload whose user has to rely on someone else's runtime. Agents make it pressing, because they start other agents without a person involved, act across organizations, and are expected to stop when told to.

### 1.1. Purpose and Next Steps

The purpose of this document is to find out whether developers and operators need evidence of agent liveness, and whether they would use it. It specifies no protocol, and that is deliberate. The author has explored one approach, to test whether the requirements in Section 6 can be met, and intends to publish it as a separate document if there is demand for it.

The author would like to hear from people who build or run agents, agent platforms and runtimes, and from those who rely on agents run by others:

1. **Need.** Have you had to know whether an agent or workload was still running, or had really stopped, and been unable to find out? What did you do instead?
2. **Demand.** If this evidence were available, would you produce it in your runtime, or check it in your service? What would stop you?
3. **Existing work.** Do you already use something that does this, or that could with a small extension?

"We do not need this, because..." is as useful an answer as "yes". Appendix A lists more specific questions. Please raise comments as issues in the source repository, <https://github.com/TomSatoGH/agent-liveness/issues>, or send them to the author by email.

## 2. Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here. In this document they state requirements on solutions (Section 6), not on implementations of this document.

The terms Attester, Attesting Environment, Target Environment, Verifier, Relying Party, Evidence and Attestation Result are used as defined in [RFC9334]. In addition:

| Term | Meaning |
|---|---|
| Agent | A workload that acts on behalf of a principal, deciding which action to take next and taking it through tools or interfaces |
| Instance | One running execution of an agent. One agent workload, named by one workload identifier [WIMSE-ARCH], can have many instances |
| Subject | An agent instance whose liveness is in question |
| Descendant | An instance started by the subject, directly or through other instances |
| Host | The runtime that executes subjects and can produce evidence about them, such as an agent platform, a container runtime or an operating environment |
| Liveness | The property that a specific agent instance is executing at a given time. It does not refer to whether a person is present, or to biometric liveness detection |
| Live set | The set of subjects that a host is executing at a given time |

## 3. The Problem

### 3.1. Existence: which agents is this host running?

Agents created by other agents are often invisible to inventory systems built for long-lived services. A host can report what it runs, but a relying party has no way to tell whether the report is complete, and no standard way to hold the host to it later.

### 3.2. Liveness: is this instance running now?

Attestation evidence is fresh when it is produced. Between one attestation and the next, a verifier cannot tell a subject that is running from one that crashed, was stopped, or was replaced.

Transport keep-alives show that a connection is open, not that a specific subject exists. Where many subjects share a host, evidence about the host says nothing about any one of them.

### 3.3. Stopping: did it actually stop?

An instruction to stop, or the revocation of a credential, is not evidence that an agent has ceased to run. Neither is silence: a subject that sends nothing may have stopped, or be idle, or be cut off. An agent may also have started others, on the same host or elsewhere, that continue without it.

This matters most between organizations. The party that orders a stop usually cannot see into the runtime where the agent was running, and has only the other party's word that it stopped.

### 3.4. The problem in RATS terms

The remote attestation architecture [RFC9334] already has the roles that are needed:

- **Who produces the evidence?** The host. It is the Attesting Environment, and the agent instances it runs are its Target Environments.
- **What signs the evidence, and why is that trusted?** A key held by the host. The host itself is attested by the layer below it, for example a confidential virtual machine or a hardware root of trust.
- **Who is the Verifier?** A party chosen by the Relying Party: its own service, or an independent one. A Relying Party may act as its own Verifier.
- **Who is the Relying Party?** A party that needs to know whether an agent is running or has stopped: an operator, a customer, a service that the agent calls, an incident responder or an auditor. It is often in a different organization from the host.
- **What does it decide?** Whether to go on relying on an agent, or to accept that a stop took effect.
- **Passport or background check?** Either could apply.

Two things are missing. First, evidence usually describes a Target Environment that exists. There is no common way to state that one no longer does, or that a list of them is complete. Second, a host may run thousands of short-lived instances, so attesting each one separately at every interval is not practical.

### 3.5. Related questions that are out of scope

| Question | Why it is separate | Where it belongs |
|---|---|---|
| Is the agent still authorized? | An agent can run after its authorization ends, and can stop while it is still valid | Authorization, credential and token status mechanisms |
| How is a stop ordered and delivered? | Delivery shows that an instruction arrived, not that it took effect | Security events, for example [ASF] |
| Can the agent still act? | Blocking an agent's actions does not end the agent | Enforcement points |
| Are its actions permitted, or as expected? | A looping agent may be fully authorized. An agent acting outside its authorization may be running normally | Policy enforcement, audit and behavioral analysis |

These connect to liveness at one point. When any of them leads to a decision to stop an agent, liveness evidence can show whether it stopped.

**Progress.** Whether a live agent is making progress, or is stuck or looping, lies between the two. A host can often observe it without knowing what the agent is authorized to do, so evidence of liveness could carry it as an option. It is not required here.

## 4. Existing Mechanisms

Each of these mechanisms addresses its own scope well. The table identifies what remains open for the three questions in Section 3.

| Mechanism | What it provides | What remains open |
|---|---|---|
| Remote attestation [RFC9334] [RFC9711] | Verifiable claims about a component, with freshness | No common way to express that an instance is still running, that a set of instances is complete, or that one is gone |
| Attestation event streams [RATS-SUBSCRIPTION] | Fresh device evidence pushed within a maximum interval | Concerns devices, not the many instances inside a host |
| Epoch markers [RATS-EPOCH] | A shared notion of freshness, including for disconnected parties | A building block. Does not define liveness evidence |
| Condition-bounded credentials [WINMAGIC-CBC] | Keys that become unusable when the workload or its required conditions are no longer present | Ends authentication silently. Others cannot tell a stopped workload from an idle or unreachable one. Not intended for short-lived workloads that share a node's hardware |
| Token lifetime and status [WIMSE-PRACTICES] [STATUS-LIST] | Short-lived tokens; revoked and suspended status | The status of a token, not of the running agent |
| Edge enforcement and tamper-evident trails [TRAIL] | Signed and witnessed records of calls that cross an edge; stops actions when authorities or witnesses go silent; shows which enclosures exist and can count admitted agents | Controls and records actions. Does not show whether a stopped agent is still running, or report on agents that work only inside one enclosure |
| Heartbeats from agents or managers [NBTP] [SAMP] | Presence reported by each agent, or observed by a manager | Cost grows with the number of agents, and a missing heartbeat proves nothing to a third party |
| Security events [SSF] [WISE] | Changes in workload credentials, posture and lifecycle, as decided by an authority | Report the decision, not the outcome. Name workloads rather than instances. A failed host cannot report its own failure |
| Gateway and API logs | Records of traffic that crossed the gateway | Blind to idle agents, internal activity and other paths |

Security events are pushed when something changes. Sending them periodically as heartbeats would flood receivers and confuse liveness with posture. Liveness evidence and change events are therefore better kept apart, with events used only for transitions.

## 5. Use Cases

### 5.1. Incident response across organizations

An agent of organization A, acting in organization B's systems, is suspected of compromise. A orders it to stop. A, and later a regulator, need evidence that the agent and everything it started have stopped, and not only that a message was delivered.

### 5.2. Runaway consumption

An agent enters a loop and starts others, consuming model capacity and incurring cost. Blocking its actions does not end the cost. The operator needs to find all the instances involved and confirm that they are gone.

### 5.3. Orphaned agents

A project ends or an employee leaves, but agents they started keep running. The organization needs a dependable account of what is still running.

### 5.4. Human oversight

Regulation of high-risk AI systems expects people overseeing a system to be able to stop it. For example, Article 14(4)(e) of the EU AI Act [EU-AI-ACT] requires that they be able to interrupt the system through a 'stop' button or a similar procedure that allows it to come to a halt in a safe state. Evidence that a system did stop would help to show that such an interruption took effect.

### 5.5. Physical processes

An agent supervises an industrial process. If its host fails or the agent stops, the process needs to detect this promptly and fall back to a safe state. Before a replacement is started, the operator needs to know that the first agent is no longer running.

### 5.6. Counterparty verification

A service receiving a request from an agent in another domain wants to confirm, before a consequential action, that the agent is running in a host that it can trust.

### 5.7. Usage accounting

Platforms charge, or allocate internal cost, by agent run time. Provider and customer need run time that is based on evidence both can verify.

### 5.8. Disconnected deployments

Hosts that are isolated or intermittently connected need to be able to show later, to a verifier, that their account of what ran has no gaps.

## 6. Requirements

These requirements apply to a mechanism for liveness evidence.

| # | Requirement |
|---|---|
| R1 | **Third-party verifiability.** Evidence MUST be verifiable by parties other than the host, using keys bound to the host's attested identity. |
| R2 | **Freshness.** Evidence MUST be bound to a challenge or a recognized freshness epoch, and MUST resist replay and reordering. |
| R3 | **Per-instance resolution.** A verifier MUST be able to determine the state of an individual subject, not only of the host. |
| R4 | **Commitment to the live set.** A host MUST be able to commit to its live set, so that a later change to its account of that set is detectable. |
| R5 | **Verifiable absence.** A host MUST be able to provide evidence that a specific subject is not in its live set, and a verifier MUST be able to distinguish a subject that has stopped from one that never existed. |
| R6 | **Scalability.** The number of signatures MUST NOT grow with the number of subjects at every interval. Hosts with very large numbers of short-lived subjects MUST be supported. |
| R7 | **Descendants.** It MUST be possible to show that a subject's descendants have stopped as well as the subject, including descendants on other hosts, within a stated set of hosts. |
| R8 | **Optional progress signals.** A mechanism MAY carry signals about whether a subject is making progress. It MUST NOT require them. |
| R9 | **Independence from authorization.** Evidence MUST be usable without knowledge of what the subject is authorized to do. The mechanism MUST NOT require the host to judge whether the subject's actions are permitted. |
| R10 | **No overstatement.** Evidence of liveness or progress MUST NOT be presented as evidence that a subject is authorized or behaving correctly. |
| R11 | **Silence.** A verifier MUST be able to detect that expected evidence is missing, and MUST NOT treat missing evidence as evidence that a subject has stopped. |
| R12 | **Disconnected operation.** The mechanism MUST support hosts that are offline for bounded periods, with continuity that can be verified on reconnection. |
| R13 | **Instance identity.** Subjects MUST be identifiable as instances of a workload identified under an existing workload identity scheme. |
| R14 | **Privacy.** Evidence SHOULD NOT disclose the contents of a live set to parties that are not entitled to learn them. |
| R15 | **Reuse.** The mechanism SHOULD use existing attestation formats and freshness mechanisms, such as [RFC9711] and [RATS-EPOCH], rather than define parallel ones. |
| R16 | **Transitions.** Changes such as an instance ending or a host becoming unreachable SHOULD be expressible as events in existing event frameworks. The evidence itself MUST NOT depend on them. |

## 7. Non-Goals

This work does not aim to:

- define agent or workload identity or naming;
- define authorization, delegation or token formats;
- define how an agent is stopped, or how a stop is ordered or delivered;
- define appraisal policy, meaning when a Relying Party should trust an agent or a host;
- judge whether an agent's actions are permitted or appropriate.

[S2A] describes how liveness evidence could fit within a wider chain of evidence, from hardware to agent action.

## 8. Security Considerations

**A host attests to its own live set.** This is the main limit of any mechanism of this kind. A compromised host can omit an agent that is still running. Evidence of absence is only as strong as the evidence for the host itself, and should not be presented as proof that is independent of the host. It is stronger when supported by other observations, such as services refusing the agent's later requests.

Solutions also need to consider:

- hosts that give different accounts to different verifiers;
- hosts that are cloned or restored from a snapshot, together with their keys;
- replayed or delayed evidence, and weaker freshness while disconnected;
- agents that start work by routes that the host does not recognize;
- attackers who suppress evidence in order to have an agent treated as unavailable;
- denial of service against hosts and verifiers.

## 9. Privacy Considerations

A live set reveals the size and shape of an organization's use of agents and, potentially, what the people behind them are doing. Changes over time and progress signals can reveal activity patterns. Solutions need to limit what is disclosed, to whom, and for how long.

## 10. IANA Considerations

None.

## 11. References

### 11.1. Normative References

- [RFC2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997, <https://www.rfc-editor.org/rfc/rfc2119>.
- [RFC8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017, <https://www.rfc-editor.org/rfc/rfc8174>.

### 11.2. Informative References

- [RFC9334] Birkholz, H., et al., "Remote ATtestation procedureS (RATS) Architecture", RFC 9334, January 2023, <https://www.rfc-editor.org/rfc/rfc9334>.
- [RFC9683] Fedorkow, G., et al., "Remote Integrity Verification of Network Devices Containing Trusted Platform Modules", RFC 9683, December 2024, <https://www.rfc-editor.org/rfc/rfc9683>.
- [RFC9711] Lundblade, L., et al., "The Entity Attestation Token (EAT)", RFC 9711, April 2025, <https://www.rfc-editor.org/rfc/rfc9711>.
- [RATS-SUBSCRIPTION] "Attestation Event Stream Subscription", draft-ietf-rats-network-device-subscription, work in progress.
- [RATS-EPOCH] Birkholz, H., et al., "Epoch Markers", draft-ietf-rats-epoch-markers, work in progress.
- [WIMSE-ARCH] Salowey, J., et al., "Workload Identity in a Multi System Environment (WIMSE) Architecture", draft-ietf-wimse-arch, work in progress.
- [WIMSE-PRACTICES] "Workload Identity Practices", draft-ietf-wimse-workload-identity-practices, work in progress.
- [WINMAGIC-CBC] Nguyen-Huu, T., Nikitin, S., and J. O'Leary, "Condition-Bounded Credentials for Workload and Agent Identity: Non-Exfiltratable Keys and Validity by Presence", draft-winmagic-wimse-condition-bounded-credentials, work in progress.
- [STATUS-LIST] Looker, T., et al., "Token Status List (TSL)", draft-ietf-oauth-status-list, work in progress.
- [TRAIL] Nassar, K., Nandakumar, S., and C. Jennings, "TRAIL: Tamper-evident Records for Agent Interactions and Liveness", draft-nassar-agentproto-trail, work in progress.
- [NBTP] Pelto, E., "NBTP", draft-nirvanai-nbtp-behavioral-trust, work in progress.
- [SAMP] Efstathiou, S. E., "Simple Agent Management Protocol (SAMP)", draft-efstathiou-samp-agent-management, work in progress.
- [SSF] Tulshibagwale, A., et al., "OpenID Shared Signals Framework Specification 1.0", 2025.
- [WISE] Lombardo, J., et al., "OpenID WISE Profile Specification 1.0", draft 04, OpenID Foundation Shared Signals Working Group, work in progress, <https://openid.github.io/ssf-wise-profile/events-rework/>.
- [ASF] Sato, T., "Cross-Domain Agent Suspension and Revocation Framework", draft-sato-ssf-agent-suspension-framework, work in progress, <https://github.com/TomSatoGH/agent-suspension-framework>.
- [S2A] Sato, T., "Silicon-to-Action Trust Chain: A Framework for Verifiable AI Agent Actions", draft-sato-s2a-trust-chain, work in progress.
- [EU-AI-ACT] Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14.

## Appendix A. Open Questions

1. **Scope.** The RATS charter names operational state, and the composition of components including nested ones, among the things that evidence may describe. Does evidence that an agent instance is running, or has stopped, fall within that?
2. **Need.** Are there cases, beyond those in Section 5, where it is not enough to know that an agent can no longer authenticate or act?
3. **Evidence or results.** Should relying parties consume evidence from the host directly, Attestation Results from a verifier, or either?
4. **Silence.** Who may report that a host has gone silent, and how do others come to trust that party?
5. **Existing work.** Could an existing mechanism, such as [TRAIL] or an EAT profile, be extended to meet these requirements?

## Appendix B. Use of AI Tools

AI tools were used in researching, drafting and editing this document. The author has reviewed the text and is responsible for its content.

## Appendix C. Document History

**-00, 21 December 2026:** first Internet-Draft. Earlier discussion drafts were published in the source repository from 13 December 2026.
