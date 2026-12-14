# Agent Liveness: Problem Statement and Requirements

"Is my agent live?" is really five questions:

1. Which agents are running?
2. Is this one executing now?
3. Is it making progress?
4. Is it still backed by a valid authorization?
5. Did it stop when told to, and can that be shown?

This repository holds a problem statement that separates those questions, explains why existing mechanisms each answer only part of them, and sets out requirements for a verifiable answer.

**Draft:** draft-sato-agent-liveness-problem-00 (14 December 2026): [HTML](draft-sato-agent-liveness-problem-00.html) · [text](draft-sato-agent-liveness-problem-00.txt) · [XML](draft-sato-agent-liveness-problem-00.xml) · [Markdown source](draft-sato-agent-liveness-problem.md)

**Status:** Discussion draft. Not submitted, and not adopted by any working group. It specifies no protocol.

## The problem

AI agents start sub-agents, run as many short-lived instances, and act across organizations. The people who run them, and the parties that rely on them, cannot reliably tell which agents are running, whether they are making progress, whether they are still authorized, or whether a stopped agent actually stopped.

- Attestation proves what a component is at one moment.
- Authorization proves what it may do.
- Security event profiles report what an authority decided.

None of them shows that an agent instance is running now, or that it no longer is.

## What the draft covers

- Five questions, kept apart from mandate conformance, which is a related but different question that is out of scope.
- How existing work maps onto them: RATS attestation and freshness, WIMSE, token status, Shared Signals and WISE, revocation closure, and recent agent-management drafts.
- Nine use cases: runaway agents, orphaned agents, cross-domain incident response, human oversight, usage accounting, physical fail-safe, disconnected hosts, counterparty checks, and stream hygiene for ephemeral agents.
- Sixteen requirements, and open questions for discussion.

## Help wanted

Comments are especially welcome from:

1. **Agent platform and runtime implementers:** how do you tell today whether an agent instance is live?
2. **Relying parties and gateway operators:** what would you need to see before trusting that an agent is live, or has stopped?
3. **RATS, WIMSE and Shared Signals participants:** where does this belong, and what existing work should it reuse?
4. **Security reviewers:** especially on host trust and absence evidence (Section 8).

Please open an issue for each point, one point per issue. See [CONTRIBUTING.md](CONTRIBUTING.md) and [NOTICE.md](NOTICE.md).

## Related work

- [RATS Architecture (RFC 9334)](https://www.rfc-editor.org/rfc/rfc9334)
- [WIMSE Architecture](https://datatracker.ietf.org/doc/draft-ietf-wimse-arch/)
- [OpenID Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) and the [WISE profile](https://openid.github.io/ssf-wise-profile/events-rework/)
- [Revocation Closure and Authority Epochs for Agent Delegation](https://datatracker.ietf.org/doc/draft-watts-oauth-agent-revocation-closure/)
- [Cross-Domain Agent Suspension and Revocation Framework](https://github.com/TomSatoGH/agent-suspension-framework): the companion draft on signalling a stop across organisations
- [Silicon-to-Action Trust Chain](https://datatracker.ietf.org/doc/draft-sato-s2a-trust-chain/)

## Contact

Tom Sato, MyAuberge K.K. · tomsato@myauberge.jp · [LinkedIn](https://www.linkedin.com/in/tomsato/)
