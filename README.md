# Test and assurance engineering for the agentic era

I build the offline-first QA stack for AI systems that *act*.

Traditional QA tests code that returns a value: it works or it crashes. Agentic AI fails differently. A prompt tweak or a model version bump can introduce silent semantic drift, a new jailbreak, or an unsafe tool-call, with no error code and no stack trace. The 2028 QA engineer tests systems that reason and take actions, and has to produce evidence that they stayed inside the lines.

Most tooling for this assumes a cloud backend. I build for the environments that cannot use one: local, on-prem, and airgapped deployments in regulated and defense settings, where nothing is allowed to leave the network.

## The stack

A complete assurance loop for a local agent, one tool per question:

| Question | Tool | Status |
|---|---|---|
| Does it still work? | [**LocalEval**](https://github.com/13crows/localeval) | shipped |
| Is it contained at runtime, and can you prove it? | [**arc**](https://github.com/13crows/arc) | shipped |
| Can it be broken? | red-team-as-regression | building |
| Can you replay the exact failure offline? | deterministic trajectory replay | planned |

## Selected work

**[LocalEval](https://github.com/13crows/localeval)** — Continuous evaluation and regression testing for local LLMs. Deterministic assertions plus an LLM-as-a-Judge with majority-vote self-consistency. Exits non-zero so it gates a CI/CD pipeline, runs entirely on local inference, and tests itself in a headless runner with the model layer mocked.

**[arc](https://github.com/13crows/arc)** — An airgapped runtime compliance gateway for AI agents. Intercepts agent tool-calls, evaluates them against a policy-as-code engine, and writes a tamper-evident SHA-256 hash-chained audit trail. Zero network egress, enforced by an automated no-egress test.

## How I build

- **Offline-first.** If it needs a cloud API to run, it does not belong in an airgapped pipeline.
- **Evidence-producing.** A test result nobody can audit later is not assurance. Tamper-evident logs and reproducible runs by default.
- **It tests itself.** A QA tool with no tests of its own is not a QA tool. Every repo ships its own suite and CI.

## Background

Years as a Principal Test Engineer architecting QA automation and reliability frameworks, now applied to generative and agentic AI. Google Professional Machine Learning Engineer certified.
