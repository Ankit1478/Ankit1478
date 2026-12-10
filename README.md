# Hi, I'm Ankit Raj

AI Engineer working on **LLM inference, evals, and AI agent security**.
I learn in public — most of my repos start as "how does this actually work?" and turn into notes, experiments, and tools.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ankit1478-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankit1478)
[![X](https://img.shields.io/badge/X-@ankit1478-000000?logo=x&logoColor=white)](https://x.com/ankit1478)

## What I'm working on

- **Inference engineering** — learning the math behind LLM inference step by step, running hands-on experiments, and exploring KV-cache layers like LMCache
- **LLM evaluation** — LLM-as-a-Judge contracts and production-style eval setups
- **AI agent security** — contributing to open-source LLM red-teaming and agent-security tooling
- **LLM monitoring** — observability for LLM apps in production: tracing, latency and cost tracking, and catching quality drift

## Featured projects

| Project | What it is |
|---|---|
| [inference-engineering-math](https://github.com/Ankit1478/inference-engineering-math) | Math needed for LLM inference engineering, learned step by step |
| [inference-lab](https://github.com/Ankit1478/inference-lab) | Hands-on LLM inference experiments |
| [LLM_AS_JUDGE](https://github.com/Ankit1478/LLM_AS_JUDGE) | LLM evaluation projects, starting with an LLM-as-a-Judge contract |
| [evals-prod](https://github.com/Ankit1478/evals-prod) | Production-style LLM evals |
| [Hermes-agents](https://github.com/Ankit1478/Hermes-agents) | AI agent experiments |



## Merged PRs by Project

### [vLLM](https://github.com/vllm-project/vllm)

7 merged PRs

- [[KV Offload] Measure tier store latency to completion, not to the next poll](https://github.com/vllm-project/vllm/pull/73152)
- [[KV Offload] Release an unscheduled plan's pins when nothing is in flight](https://github.com/vllm-project/vllm/pull/72908)
- [[KV Offload] Direct FS: forget failed loads and require every rank's file](https://github.com/vllm-project/vllm/pull/72259)
- [[KV Offload] Drop the retained key when a promotion's chunk release is deferred](https://github.com/vllm-project/vllm/pull/71923)
- [[KV Offload] Reject canonical_layout for specs that don't support it](https://github.com/vllm-project/vllm/pull/70637)
- [[Frontend] Rebuild echoed text when the tokenizer truncates the prompt](https://github.com/vllm-project/vllm/pull/70121)
- [[HiSparse][NIXL] Import shared host KV on every node's host leader](https://github.com/vllm-project/vllm/pull/69901)

### [humanbound-firewall](https://github.com/humanbound/humanbound-firewall)

4 merged PRs

- [fix(llm): the default Gemini model is one Google still serves](https://github.com/humanbound/humanbound-firewall/pull/63)
- [fix(config): raise the default judge timeout from 5 to 30 seconds](https://github.com/humanbound/humanbound-firewall/pull/53)
- [fix(tier0): stop blocking text that needs invisible formatting characters](https://github.com/humanbound/humanbound-firewall/pull/51)
- [fix(llm): make the Claude provider work with SDK 1.x and thinking models](https://github.com/humanbound/humanbound-firewall/pull/49)

### [agentic_security](https://github.com/msoedov/agentic_security)

3 merged PRs

- [Unmark the ci pins now that #369 has landed](https://github.com/msoedov/agentic_security/pull/373)
- [Make agentic_security ci fail a build when a module exceeds max_th](https://github.com/msoedov/agentic_security/pull/369)
- [Add an opt-in scan evaluation suite](https://github.com/msoedov/agentic_security/pull/368)

### [Adrian](https://github.com/secureagentics/Adrian)

1 merged PR

- [Sync alerts.json with the judge prompt taxonomy](https://github.com/secureagentics/Adrian/pull/97)

### [figuringout](https://github.com/aadeshkulkarni/figuringout)

1 merged PR

- [Fix: Redirect to signin page](https://github.com/aadeshkulkarni/figuringout/pull/32)

## Security Advisories

Vulnerabilities I reported privately and was credited for as reporter.

### [humanbound-firewall](https://github.com/humanbound/humanbound-firewall)

3 credited advisories

- **[GHSA-vxpw-754f-ggrm](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-vxpw-754f-ggrm)** · High — LangChain adapter does not screen message content that is a list of blocks, bypassing the firewall for MCP and multimodal content (patched in 0.3.3)
- **[GHSA-gj79-4h8c-wpgf](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-gj79-4h8c-wpgf)** · Moderate — Tier 3 provider refusals are treated as 'no verdict', so fail-open deployments pass the attacks the provider refused (patched in 0.3.3)
- **[GHSA-9m82-h4c2-624m](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-9m82-h4c2-624m)** · Moderate — Payload that is not encodable text makes the engine fail after the verdict, so a fail-open deployment passes a payload the judge blocked (patched in 0.3.2)

Always open to talking about inference, evals, and agent security — reach out on LinkedIn or X.
