# Hi, I'm Ankit Raj

**Inference engineer** working on KV-cache correctness in distributed LLM serving.
I contribute fixes to **vLLM**, **SGLang**, **LMCache**, **NVIDIA Dynamo** and **SemiAnalysis InferenceX**, covering KV offload and tiering, prefill/decode disaggregation (NIXL) and pipeline-parallel storage. I also do security research on AI agent firewalls.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ankit1478-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankit1478)
[![X](https://img.shields.io/badge/X-@ankit1478-000000?logo=x&logoColor=white)](https://x.com/ankit1478)

**21 merged PRs** in open-source AI infrastructure · **10 in vLLM** · **1 in NVIDIA Dynamo** · **1 in SemiAnalysis InferenceX** · **3 credited security advisories**

## Focus areas

- **KV offload and tiering (vLLM):** store latency, pin release, failed loads, retained keys and layout validation
- **Disaggregated serving:** NIXL KV transfer between prefill and decode, abort handling and multi-node host leaders
- **Pipeline-parallel KV storage:** keying storage pages by pipeline stage across SGLang HiCache backends (EIC, HF3FS, NIXL)
- **AI agent security:** finding and responsibly reporting firewall bypasses in LLM guardrail tooling

## Merged PRs

### [vLLM](https://github.com/vllm-project/vllm) · 10 merged

- [[KV Offload] Keep a drained request's reused prefix in the CPU tier](https://github.com/vllm-project/vllm/pull/75225)
- [[HiSparse] Keep decode top-k rows across ShardQ's token-sharded call](https://github.com/vllm-project/vllm/pull/73601)
- [[KV Offload] Count a drain's declines only after a completed transfer](https://github.com/vllm-project/vllm/pull/74283)
- [[KV Offload] Measure tier store latency to completion, not to the next poll](https://github.com/vllm-project/vllm/pull/73152)
- [[KV Offload] Release an unscheduled plan's pins when nothing is in flight](https://github.com/vllm-project/vllm/pull/72908)
- [[KV Offload] Direct FS: forget failed loads and require every rank's file](https://github.com/vllm-project/vllm/pull/72259)
- [[KV Offload] Drop the retained key when a promotion's chunk release is deferred](https://github.com/vllm-project/vllm/pull/71923)
- [[KV Offload] Reject canonical_layout for specs that don't support it](https://github.com/vllm-project/vllm/pull/70637)
- [[Frontend] Rebuild echoed text when the tokenizer truncates the prompt](https://github.com/vllm-project/vllm/pull/70121)
- [[HiSparse][NIXL] Import shared host KV on every node's host leader](https://github.com/vllm-project/vllm/pull/69901)

### [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) · 1 merged

- [fix(vllm): record the offload connector on PdConnector cache hits](https://github.com/ai-dynamo/dynamo/pull/20297)

### [SemiAnalysis InferenceX](https://github.com/SemiAnalysisAI/InferenceX-app) · 1 merged

- [fix(ingest): show vLLM CPU offload hits as host cache](https://github.com/SemiAnalysisAI/InferenceX-app/pull/2348)

### [humanbound-firewall](https://github.com/humanbound/humanbound-firewall) · 4 merged

- [fix(llm): the default Gemini model is one Google still serves](https://github.com/humanbound/humanbound-firewall/pull/63)
- [fix(config): raise the default judge timeout from 5 to 30 seconds](https://github.com/humanbound/humanbound-firewall/pull/53)
- [fix(tier0): stop blocking text that needs invisible formatting characters](https://github.com/humanbound/humanbound-firewall/pull/51)
- [fix(llm): make the Claude provider work with SDK 1.x and thinking models](https://github.com/humanbound/humanbound-firewall/pull/49)

### [agentic_security](https://github.com/msoedov/agentic_security) · 3 merged

- [Unmark the ci pins now that #369 has landed](https://github.com/msoedov/agentic_security/pull/373)
- [Make agentic_security ci fail a build when a module exceeds max_th](https://github.com/msoedov/agentic_security/pull/369)
- [Add an opt-in scan evaluation suite](https://github.com/msoedov/agentic_security/pull/368)

<details>
<summary>Other merged PRs (2)</summary>

- [Adrian-OSS](https://github.com/secureagentics/Adrian-OSS): [Sync alerts.json with the judge prompt taxonomy](https://github.com/secureagentics/Adrian-OSS/pull/97)
- [figuringout](https://github.com/aadeshkulkarni/figuringout): [Fix: Redirect to signin page](https://github.com/aadeshkulkarni/figuringout/pull/32)

</details>

## Security advisories

Reported privately and credited as reporter on [humanbound-firewall](https://github.com/humanbound/humanbound-firewall):

- **[GHSA-vxpw-754f-ggrm](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-vxpw-754f-ggrm)** · High: the LangChain adapter skipped list-of-blocks message content, which bypassed the firewall for MCP and multimodal input (patched in 0.3.3)
- **[GHSA-gj79-4h8c-wpgf](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-gj79-4h8c-wpgf)** · Moderate: Tier 3 provider refusals were treated as "no verdict", so fail-open deployments let refused attacks through (patched in 0.3.3)
- **[GHSA-9m82-h4c2-624m](https://github.com/humanbound/humanbound-firewall/security/advisories/GHSA-9m82-h4c2-624m)** · Moderate: non-encodable payloads crashed the engine after the verdict, so fail-open deployments passed blocked payloads (patched in 0.3.2)

## Currently working on

Open fixes in progress for **vLLM** (6 PRs: KV connector, HiSparse, NIXL), **SGLang** (3 PRs: HiCache pipeline-parallel keys) and **LMCache** (2 PRs: GDS transfer checks, IPC defaults).

## Learning in public

| Project | What it is |
|---|---|
| [kv-cache-from-scratch](https://github.com/Ankit1478/kv-cache-from-scratch) | Simple-English notes on how LLMs store the KV cache and how vLLM manages it, from first principles |
| [inference-engineering-math](https://github.com/Ankit1478/inference-engineering-math) | The math behind LLM inference, step by step |
| [inference-lab](https://github.com/Ankit1478/inference-lab) | Hands-on LLM inference experiments |
| [Kv_cache](https://github.com/Ankit1478/Kv_cache) | Prefill vs decode and paged KV cache, demonstrated on SmolLM2 |
| [LLM_AS_JUDGE](https://github.com/Ankit1478/LLM_AS_JUDGE) | LLM-as-a-Judge evaluation contracts |
| [evals-prod](https://github.com/Ankit1478/evals-prod) | Production-style LLM evals |

---

Happy to talk about inference, KV caching or agent security. Reach out on [LinkedIn](https://www.linkedin.com/in/ankit1478) or [X](https://x.com/ankit1478).
