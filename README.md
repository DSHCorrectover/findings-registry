# Correctover Findings Registry — Agent Reliability Findings, Numbered

> 🎯 **[Battlefield record](https://correctover-api.pages.dev/battlefield)** — independent, reproducible verification results against upstream projects. Every claim carries its evidence anchor; replay everything, trust nothing.

Independent findings across AI agent architectures. Each finding gets a stable ID (`CF-YYYY-NNNN`) and a public paper trail. Scope is deliberately **cross-architecture**: tool-permission trust granularity, cryptographic verification behavior, client key management, session/identity binding — not limited to any single protocol.

Findings are responsibly disclosed upstream first. Links below point to the public upstream records.

**Positioning**: These findings feed Correctover’s Independent Authorization Verification work — we certify that an agent’s action did not exceed the authorization it was actually granted, with evidence a third party can re-verify offline. See [correctover-recovery-admission](https://github.com/DSHCorrectover/correctover-recovery-admission) and the main [Correctover profile](https://github.com/DSHCorrectover).

## 2026

| ID | Vendor | Repo / Asset | Architecture class | Status | Public record |
|---|---|---|---|---|---|

### Assertion-grade (added 2026-11-29, post CF-2026-0008 incident)

Every finding row must carry an assertion grade in its status cell. Grades:
- `A-structural`: source-anchored observation only (line refs verified). May NOT use attack-narrative language. Never upgrade without repro.
- `A-dynamic`: reproduced locally against the real artifact (script or test committed).
- `A-poc`: end-to-end two-party repro committed and re-runnable by third parties.

Incident anchor: CF-2026-0008 (#18667, 2026-11-29) — all line refs were true, the claimed attack path was not reachable (App catch is repair-and-rethrow). Published as A-structural; had the grade system existed, the "two executions" framing would have been forbidden at publication. Gate tool: `tools/callgraph-gate.py` (Correctover workspace) — caller-graph trace before any reachability assertion.

| CF-2026-0001 | paulmillr (community) | noble-curves | Cryptography — Ed25519 verification accepts small-order public keys (RFC 8032 §8.8) across library versions | Open upstream | [noble-curves#261](https://github.com/paulmillr/noble-curves/issues/261) · corpus: [verifier-divergence-corpus](https://github.com/DSHCorrectover/verifier-divergence-corpus) |
| CF-2026-0002 | OpenAI | openai-agents-python | Tool-permission — server-declared `_meta` overrides application policy precedence | Open upstream | [openai-agents-python#6093](https://github.com/openai/openai-agents-python/issues/6093) |
| CF-2026-0003 | OpenAI | openai-agents-python | Tool-permission — dict-shaped `needs_approval` fails open for unlisted tools on remote-controlled tool lists | Open upstream | [openai-agents-python#6094](https://github.com/openai/openai-agents-python/issues/6094) |
| CF-2026-0004 | Alibaba | QwenLM/qwen-code | Tool-permission — AUTO-mode classifier bypassed entirely by server-level MCP trust; newly added tools execute with zero review | **Official-fix-shipped (P1, category/security, scope/vulnerability)** — triage bot verified all three code claims (2026-11-19); maintainer ruling option (b) (qqqys, 2026-12-07); official fix PR #19379 merged same day and issue #17854 closed completed (yiliang114, 2026-12-07); our redundant independent implementation + mutation-verified tests offered upstream via PR #19389 | [qwen-code#17854](https://github.com/QwenLM/qwen-code/issues/17854) · [fix #19379](https://github.com/QwenLM/qwen-code/pull/19379) |
| CF-2026-0005 | Google | google-gemini/gemini-cli | Tool-permission — server-level MCP trust approves all future tools, no first-seen confirmation (origin of the family pattern; affects downstream forks) | Open upstream | [gemini-cli#30369](https://github.com/google-gemini/gemini-cli/issues/30369) |
| CF-2026-0006 | ByteDance | UI-TARS-desktop | Client key management — app-level device-registration signing key compiled into every distributed Electron bundle | Coordinated disclosure (upstream repo archived) | Build-chain evidence documented in CF log; publication pending vendor contact |
| CF-2026-0007 | Amazon (AWS) | amazon-q-developer-cli | Permission boundary — built-in `ExecuteCmd`/`SpawnSubagent` return unconditional Allow (no allowed_tools consult, no approval flow) while third-party MCP tools get an `Ask` fallback; plus Ls gated by fs_write settings | Open upstream | [amazon-q-developer-cli#3936](https://github.com/aws/amazon-q-developer-cli/issues/3936) |
| CF-2026-0008 | Alibaba | QwenLM/qwen-code | Tool-replay — MCP App tools bypass the executor-boundary invocation guard on reconnect; server-self-reported annotations decide replay; declared repair-only invariant not enforced (QwenLM/qwen-code#18667) | **Triaged P3** (2026-11-29, A-structural): structural hardening — declared-invariant mismatch, no live bypass; repair-only contract hardening PR in progress |
| CF-2026-0009 | Alibaba | alibaba/spring-ai-alibaba | Tool-permission — unconfigured ToolPermissionPolicy fails open (ALLOW) for all tool calls incl. MCP tools, no first-seen review (AgentToolNode L222-225) | Open upstream — structural observation filed with three resolution shapes (a: MCP review-by-default, b: documented fail-open, c: safer ordered() fallback) | [spring-ai-alibaba#5170](https://github.com/alibaba/spring-ai-alibaba/issues/5170) |

## Family patterns

- **Server-granularity trust antipattern** (CF-2026-0002/0003/0004/0005): four independent implementations — OpenAI, Alibaba, Google (and its fork family) — grant remote-controlled servers blanket approval that outlives the tool list the user actually saw. We track this as one antipattern with per-vendor instances.
- **Client-held signing keys** (CF-2026-0006): attestation keys shipped inside user-extractable bundles invert the trust direction of the protocol they sign.

## Method

Every finding is verified against published source (release wheels/packages or repo `main`) before disclosure; claims without a reproducible chain are not filed. Corrections are welcome and will be logged.

---
Maintained by Correctover — Independent Authorization Verification. Neutral, vendor-neutral evidence.
