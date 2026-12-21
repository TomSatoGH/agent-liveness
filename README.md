# Agent Liveness: Problem Statement and Requirements

"Is the agent live?" sounds like a simple question. This repository holds a problem statement that separates three questions behind it:

1. **Existence:** which agents is this host running?
2. **Liveness:** is this agent instance running now?
3. **Stopping:** did an agent that was told to stop, and everything it started, actually stop?

It explains what existing mechanisms contribute, where they leave gaps, and what evidence that a third party can verify would need to provide.

**Draft:** draft-sato-agent-liveness-problem-00 (21 December 2026): [Datatracker](https://datatracker.ietf.org/doc/draft-sato-agent-liveness-problem/) · [HTML](draft-sato-agent-liveness-problem-00.html) · [text](draft-sato-agent-liveness-problem-00.txt) · [XML](draft-sato-agent-liveness-problem-00.xml) · [Markdown source](draft-sato-agent-liveness-problem.md)

**Status:** Individual Internet-Draft, submitted on 21 December 2026. Not adopted by any working group. It specifies no protocol.

## The problem

AI agents start other agents, often run for only a few seconds, and act across organizations. The people who run them, and the parties that rely on them, cannot reliably tell which agents are running or whether a stopped agent actually stopped.

- Attestation shows what a component is when the evidence is produced.
- Authorization establishes what it may do.
- Security events report what an authority decided.

None of them shows, to someone outside the host, that an agent instance is running now, or that it is gone.

## What the draft covers

- The three questions, and how they look in terms of the RATS architecture.
- Related questions that belong elsewhere: whether an agent is authorized, how a stop is ordered, and whether an agent behaves as it should.
- What existing work provides: attestation and freshness, condition-bounded credentials, token status, edge enforcement, agent heartbeats and security events.
- Eight use cases, sixteen requirements, and open questions.

It specifies no protocol, and that is deliberate. The first step is to find out whether developers and operators need this.

## Help wanted

We would like to hear from people who build or run agents, agent platforms and runtimes, and from those who rely on agents run by others:

1. **Need.** Have you had to know whether an agent or workload was still running, or had really stopped, and been unable to find out? What did you do instead?
2. **Demand.** If this evidence were available, would you produce it in your runtime, or check it in your service? What would stop you?
3. **Existing work.** Do you already use something that does this, or that could with a small extension?

"We do not need this, because..." is as useful an answer as "yes".

Please open an issue for each point, one point per issue. See [CONTRIBUTING.md](CONTRIBUTING.md) and [NOTICE.md](NOTICE.md).

## Related work

- [RATS Architecture (RFC 9334)](https://www.rfc-editor.org/rfc/rfc9334)
- [WIMSE Architecture](https://datatracker.ietf.org/doc/draft-ietf-wimse-arch/)
- [OpenID Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) and the [WISE profile](https://openid.github.io/ssf-wise-profile/events-rework/)
- [Cross-Domain Agent Suspension and Revocation Framework](https://github.com/TomSatoGH/agent-suspension-framework): the companion draft on signalling a stop across organisations
- [Silicon-to-Action Trust Chain](https://datatracker.ietf.org/doc/draft-sato-s2a-trust-chain/)

## Contact

Tom Sato, MyAuberge K.K. · tomsato@myauberge.jp · [LinkedIn](https://www.linkedin.com/in/tomsato/)
