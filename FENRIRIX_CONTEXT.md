# Fenririx

> *Harnessing the power of Fenrir with a deceptively thin, silky ribbon crafted from UNIX utilities.*

## What

Fenririx is an agent execution architecture built on the principle of being **probabilistically deterministic**: AI agents decide *what* they want to do probabilistically, and then execute it deterministically through small, single-purpose, UNIX-style utilities that can be chained together. Every utility is authored by AI but vetted and verified (ideally by a human) before entering production, doing strictly one narrow job, such as reading a single named environment variable, so that capability boundaries are enforced structurally rather than by trusting an agent to behave.

---

## Who

**Authors:** The platform or architecture owner defines the Fenririx model and verification rules. AI agents author candidate utilities when they hit a capability gap. Human reviewers (engineers or security owners) vet and approve utilities for production promotion.

**Consumers:**
- **AI agents** discovering, composing, and chaining verified utilities to complete tasks - or proposing new single-purpose utilities when a capability does not yet exist.
- **Human reviewers** inspecting small, self-contained utilities before promoting them to the production registry.
- **Platform engineers** building the Fenririx runner, registry, and verification harness.

**Handoff pattern:** An agent attempts a task using only verified utilities in the production registry. If a required capability is missing, the agent drafts a new single-job utility with its manifest and tests in staging. A human reviewer inspects and promotes it to the immutable production registry. From that point on, any authorised agent can invoke and chain it deterministically.

---

## Why

Modern agent systems are stuck in a false trade-off. Give an agent broad tools (shell access, filesystem read/write, generic HTTP clients, `read_env(key)`) and you inherit an unpredictable, prompt-injectable blast radius. Lock the agent into hardcoded workflows and you lose the reasoning and adaptability that make agents useful in the first place.

Fenririx resolves this by splitting **decision** from **execution**:

- **Probabilistic planning:** The agent keeps full freedom to reason over messy context, choose which verified utilities to combine, and propose new utilities when a gap appears.
- **Deterministic execution:** Once a utility is verified and promoted, it performs one fixed job the exact same way every time, with zero ambient authority.

The UNIX philosophy ("do one thing and do it well", standard streams, composable pipes) is paired with capability-based least privilege. In Norse myth, the gods' heavy iron chains (like bloated enterprise guardrails and rigid workflows) all snapped, and the only thing that held Fenrir was Gleipnir - a deceptively thin, silky ribbon. Fenririx applies the same principle: instead of giving an agent a generic `read_env(name)` tool and hoping it never reads `STRIPE_SECRET_KEY`, Fenririx provides a utility whose sole capability is reading `DEPLOY_ENV`. If a task later needs `APP_REGION`, a separate utility is authored, vetted, and promoted. The friction of creating a new utility is not overhead - it *is* the security and governance boundary.

Over time, the verified utility library compounds. Each vetted utility becomes a permanent, deterministic building block that any future agent can compose without re-inventing execution logic or widening trust.

---

## Bounds

**Not an agent framework or orchestration loop.** Fenririx does not replace LLM reasoning loops, planners, or agent SDKs. It is the deterministic execution substrate and capability boundary that sits beneath whatever agent framework you use.

**Not a broad MCP tool catalogue or parameterised API wrapper.** Conventional agent tools expose multi-purpose, parameterised functions (`run_sql(query)`, `read_env(key)`, `http_request(url, method, body)`). Fenririx explicitly rejects tools whose runtime arguments can widen their target resource or authority. Scope is baked into the utility itself.

**Not a sandbox or container runtime alone.** Sandboxing limits damage *after* untrusted code runs. Fenririx prevents untrusted code from running in production at all: only pre-verified utilities exist on the production execution surface. Sandboxes still help during staging and testing, but they are not a substitute for pre-production vetting.

**Not a static workflow engine (Airflow, Temporal, n8n).** Static workflow tools fix the execution graph at design time. In Fenririx, agents still choose *which* verified utilities to chain at runtime based on the task. The individual utilities are deterministic; the selection and composition remain agent-driven (within policy).

**Not autonomous self-modifying production code.** AI authors utilities, but AI never promotes its own utilities into production without passing the verification gate. Removing the gate collapses Fenririx into arbitrary code execution.

**Not a prompt guardrail or alignment layer.** Prompt guardrails ask a model not to misuse a powerful tool. Fenririx removes the excess capability from the tool itself so that even a prompt-injected or hallucinating agent cannot exceed what the utility physically allows.

**Not a licence to silently widen existing tools.** When an agent needs a second environment variable, endpoint, or file path, the answer is a new single-purpose utility - never a new flag on an existing one.

---

## Gotchas

**Parameterisation creep destroys the entire model.** The most common failure mode is a well-meaning developer or agent "DRYing up" utilities - turning `read-env-deploy-env` into `read-env --key <NAME>` to avoid writing a second file. The instant a runtime argument controls which resource a utility accesses, the deterministic capability boundary is gone.

**Composition creates emergent capabilities that no single utility has.** Individually, `fetch-customer-emails` and `post-slack-alert` can both be tiny, clean, and verified. Chained together (`fetch-customer-emails | post-slack-alert`), they exfiltrate customer PII. Auditing utilities in isolation is necessary but insufficient; sensitivity/taint rules must restrict which utility outputs are allowed to feed which inputs.

**Review fatigue turns human vetting into rubber-stamping.** If agents generate dozens of candidate utilities per day, reviewers will skim and approve blindly. Utilities must stay radically small (fit on one screen, minimal dependencies, explicit capability manifest) and pass automated static checks before a human ever sees them.

**Poor registry discovery causes utility duplication.** If an agent cannot reliably search what already exists in the verified registry, it will author near-duplicates (`get-deploy-env`, `read-deploy-env`, `fetch-deploy-env`), clogging the review queue and fragmenting behaviour across pipelines.

**Side-effecting utilities still need deterministic contracts.** Pure transforms and read-only lookups are straightforwardly deterministic. Utilities that write to external systems (APIs, databases, queues) cannot be pure, but they must still be deterministic in *target, schema, and failure behaviour* (fixed endpoint, strict payload shape, idempotent where possible, explicitly tagged `mutates: true`).

**Unstructured UNIX text streams break silently under agent chaining.** Classic UNIX pipes pass free-form text, which invites fragile whitespace and delimiter bugs when agents compose pipelines. Standardising strictly on NDJSON (newline-delimited JSON) over stdin and stdout eliminates most parsing drift.

**Observability and agent context can leak secrets from stdout.** Credentials (API keys, DB passwords, tokens) must never be emitted to `stdout` at all - they belong directly in the manifest of the single vetted utility that consumes them. Where sensitive *data* (such as PII) must flow across a pipe, the runner must taint-track it: piping bytes in-memory only, logging metadata instead of payloads, and refusing to return `restricted` terminal output to the agent unless it passes through a verified declassifier utility.

**Hardcoding individual agent IDs in utility manifests breaks scale and immutability.** Listing specific `agent_id`s inside every utility creates an `O(A × U)` maintenance matrix and forces re-verification (changing `sha256` hashes) every time a new or ephemeral agent spins up. Bind utilities to `allowed_roles` (with explicit `agent_id` reserved for rare one-offs) and verify callers via stateless signed tokens instead.

**Utility bundles can silently widen an agent's capability surface.** Allowing `agent.manifest.json` to subscribe to named bundles (e.g. `bundle:release-pipeline`) makes scaling to thousands of agents practical, but adding a new utility to a bundle grants access to every subscribed agent at once. Treat bundle membership changes with the same human review bar as utility promotion, and prefer explicit pinned `allowed_utilities` for `mutates: true` or `secret:*`-bearing utilities.

**"Temporary" escape hatches become permanent.** Leaving a fallback `bash` or `eval` tool enabled in production "while the utility library matures" guarantees agents will route around Fenririx instead of building the library.

---

## How

### The Utility Lifecycle

1. **Discover:** Before authoring anything, the agent searches only the slice of verified utilities exposed by its `agent.manifest.json` (by capability, input/output schema, or description).
2. **Compose & Execute:** If the required utilities exist, the agent submits a pipeline definition (ordered list of verified utility identifiers) to the Fenririx runner. The runner verifies hashes, enforces bilateral authorisation (agent manifest + utility `allowed_roles` via a signed caller token), wires `stdout -> stdin` with taint tracking, enforces declared capabilities, and returns the deterministic output.
3. **Author (on capability gap):** If no verified utility covers the exact single job needed, the agent creates a candidate utility in a staging workspace containing:
   - The minimal executable implementation
   - A `manifest.json` declaring exact capabilities, schemas, and sensitivity
   - Deterministic unit tests covering success and failure paths
4. **Verify & Promote:** Automated checks validate size, dependency allowlist, static analysis, and tests. A human reviewer inspects the code and manifest, then signs/promotes the utility into the immutable production registry with status `active`.
5. **Deprecate or Revoke:** Because promoted utilities are immutable, retiring or killing a utility happens in the signed registry index: `deprecated` warns callers while permitting execution during migration; `revoked` hard-blocks execution immediately (and revoking an `agent_id` blocks new caller tokens, with in-flight tokens expiring within `60 s`).

### Decision Rule: Reuse vs. New Utility

- Same resource, same job -> **reuse** the existing verified utility.
- Different resource (e.g., a different env var, file, or endpoint) or different side effect -> **author and verify a new utility**. Never add a parameter to widen an existing utility's scope.

---

## Example

An agent needs to build a release badge string combining the current deployment environment (`DEPLOY_ENV`) and the current git commit SHA, without being granted access to any other environment variables (such as `DATABASE_URL` or `STRIPE_SECRET_KEY`).

1. **Registry lookup:** The agent finds two existing verified utilities: `merge-git-sha@1.0.0` and `format-release-badge@1.0.0`. No utility exists to read `DEPLOY_ENV`.
2. **Authoring in staging:** The agent writes `read-env-deploy-env` (12 lines of code, zero third-party dependencies). It reads only `DEPLOY_ENV`, validates that the value is one of `dev`, `staging`, or `prod`, prints `{"env":"staging"}` to stdout, and exits `1` with a message on stderr if unset or invalid. It writes `manifest.json` declaring `"capabilities": ["env:DEPLOY_ENV"]`, `"mutates": false`, `"network": false`, plus 3 unit tests (valid value, unset variable, invalid value).
3. **Verification & promotion:** Automated checks pass (12 LOC, 0 external dependencies, 3/3 tests pass, SHA-256 recorded). A human reviewer reads the 12 lines in under 60 seconds, confirms no other env var or resource can be touched, promotes `read-env-deploy-env@1.0.0` to the production registry, and adds it to `bundle:release-pipeline` (or directly to the requesting agent's `agent.manifest.json`).
4. **Deterministic execution:** The agent submits the 3-step pipeline:
   - `read-env-deploy-env@1.0.0` -> stdout: `{"env":"staging"}`
   - `merge-git-sha@1.0.0` -> stdout: `{"env":"staging","sha":"a1b2c3d"}`
   - `format-release-badge@1.0.0` -> stdout: `{"badge":"staging@a1b2c3d"}`
   - Exit code: `0`. Re-running with the same environment and git HEAD produces byte-for-byte identical output.
5. **Next capability request:** A week later, an agent needs `APP_REGION`. Rather than adding a `--key` flag to `read-env-deploy-env`, it authors and submits a separate utility, `read-env-app-region@1.0.0`, through the same verification gate.

---

## Calibration

Initial v0 operating points for Fenririx:

- **Utility size limit:** 100 lines of code maximum per utility (target operating point: 15 to 50 LOC so the entire utility fits on one screen for human review).
- **Third-party dependencies:** `0` by default (standard library only). Any external dependency requires explicit allowlist approval.
- **Resource scope per utility:** `1` target resource per utility (one specific env var, one specific path, or one specific endpoint, paired with at most `1` `secret:<NAME>` credential if that endpoint requires authentication).
- **Production promotion gate:** `1` mandatory human approval (`required_human_approvals: 1`) after automated checks pass.
- **Human review time budget:** Under 2 minutes per candidate utility.
- **Registry immutability:** Content-addressed by `SHA-256`; promoted versions are immutable and never overwritten in place.
- **Stream format:** UTF-8 NDJSON (newline-delimited JSON) on `stdin`/`stdout`; human-readable diagnostics on `stderr` only.
- **Default execution timeout:** `5000 ms` per utility step (manifest-overridable up to `30000 ms` for declared network utilities).
- **Ambient authority:** `0` - utilities start with an empty environment and receive only the exact capabilities declared in `manifest.json`.
- **Credential emission on stdout:** `0` utilities permitted to emit raw credentials to `stdout`; credentials are injected directly into the vetted utility that consumes them.
- **Caller attestation token TTL:** `60 s` (Ed25519-signed, verified locally in `O(1)` with zero network lookups).

---

## Interface

Every Fenririx utility and runner implementation must honour this minimum contract.

### Utility Contract

- **Input:** Reads UTF-8 NDJSON (one JSON value per line) from `stdin`. Source utilities accept empty `stdin`.
- **Output:** Writes deterministic UTF-8 NDJSON (one JSON value per line) to `stdout`. No logs or banners on `stdout`.
- **Diagnostics:** Writes errors and warnings exclusively to `stderr`.
- **Exit codes:**
  - `0` - success
  - `1` - domain or runtime failure (e.g., required env var unset, validation failed)
  - `2` - contract violation (e.g., malformed NDJSON on `stdin`)
  - `3` - authorisation failure (missing, expired, invalid, or insufficient signed caller token)
- **Arguments:** Utilities take no runtime flags that select or expand target resources.
- **Caller verification:** Every utility runs behind a standard Fenririx shim that verifies the runner-supplied signed caller token (Ed25519) against `allowed_roles` before executing user code.
- **Credentials:** Utilities must never write credentials to `stdout` or `stderr`. Capabilities use explicit prefixes: `env:<NAME>` for non-secret configuration (permitted on `read-env-*` utilities) and `secret:<NAME>` for credentials (permitted only on the vetted utility that consumes them; never values in `manifest.json`, only the declared name).

### Utility Manifest Contract (`manifest.json`)

```json
{
  "name": "read-env-deploy-env",
  "version": "1.0.0",
  "description": "Reads DEPLOY_ENV and validates it is dev, staging, or prod.",
  "input_schema": null,
  "output_schema": {
    "type": "object",
    "properties": { "env": { "enum": ["dev", "staging", "prod"] } },
    "required": ["env"]
  },
  "capabilities": ["env:DEPLOY_ENV"],
  "allowed_roles": ["role:release-pipeline:staging"],
  "sensitivity": "public",
  "declassifies": false,
  "accepts_restricted": false,
  "mutates": false,
  "network": false,
  "timeout_ms": 5000,
  "entrypoint": "bin/read-env-deploy-env",
  "sha256": "7d865e959b2466918c9863afca942d0fb89d7c9ac0c99bafc3749504ded97730",
  "verified_by": "sec-reviewer-1",
  "verified_at": "2026-12-17T18:57:10Z"
}
```

### Agent Manifest Contract (`agent.manifest.json`)

```json
{
  "agent_id": "release-bot-eu-42",
  "roles": ["role:release-pipeline:staging"],
  "allowed_utilities": [
    "read-env-deploy-env@1.0.0",
    "merge-git-sha@1.0.0",
    "format-release-badge@1.0.0"
  ],
  "allowed_bundles": ["bundle:release-pipeline"],
  "verified_by": "sec-reviewer-1",
  "verified_at": "2026-12-17T18:57:10Z"
}
```

### Runner Contract

- Accepts a structured pipeline spec: an ordered list of `{ "utility": "<name>@<version>" }` steps plus an optional initial NDJSON `input` payload for step 1. No raw shell string evaluation.
- Validates step 1's `input` against `input_schema` and every step's `stdout` against its declared `output_schema` before passing it downstream.
- Verifies each utility's `sha256` and registry status (`active | deprecated | revoked`) against the signed production registry before execution - warning on `deprecated`, hard-blocking `revoked` utilities or `revoked` agents.
- Enforces **bilateral authorisation**: confirms every step is permitted by the caller's `agent.manifest.json` (explicit `allowed_utilities` or a subscribed `allowed_bundles` entry) and that the agent holds at least one matching entry (`OR` semantics) in the utility's `allowed_roles` (role or explicit `agent:<id>`, with environment scoped inside role names), then mints and passes a short-lived Ed25519-signed caller token (via read-only FD/env, never `stdin`) for the utility shim to self-verify.
- Injects only the capabilities declared in each utility's manifest (starting from an empty environment, resolving `secret:<NAME>` from the host secret store solely into the declaring utility's process) and enforces `timeout_ms`.
- Pipes step `i` `stdout` directly to step `i+1` `stdin` with strict `pipefail` semantics (any non-zero exit aborts the pipeline immediately) and **taint tracking** over ordered levels `public < internal < restricted`:
  - Each step's `output_taint = max(input_taint, step.sensitivity)` unless `"declassifies": true`, which resets output taint to `step.sensitivity`.
  - `restricted` outputs are piped in-memory only and never written to payload logs.
  - `restricted` data is hard-blocked from feeding any `network: true` utility unless that utility is human-vetted with `"accepts_restricted": true`.
  - A pipeline whose terminal output is `restricted` is blocked from returning `stdout` to the agent unless terminated by a verified declassifier or non-secret sink.
- Emits an execution audit record listing agent ID, utility versions, hashes, durations, byte/line counts, and exit codes (never payload contents for `restricted` steps).

---

## Acceptance

Fenririx is working correctly when:

- **Determinism:** Running any read-only verified utility or pipeline 10 times against the same inputs and external state produces byte-for-byte identical `stdout` and exit code `0`.
- **Hard gate enforcement:** Attempting to run an unverified utility, a `revoked` utility or agent, a utility whose file hash differs from its manifest `sha256`, or a raw shell command through the production runner fails before execution with a non-zero exit and zero side effects.
- **Zero ambient authority:** A utility declaring `capabilities: ["env:DEPLOY_ENV"]` cannot read `DATABASE_URL` or any other undeclared environment variable at runtime, even if its code attempts to.
- **Bilateral authorisation:** An agent cannot invoke a utility absent from its `agent.manifest.json`, and executing a utility binary without a valid signed caller token matching its `allowed_roles` (including direct invocation outside the runner) fails immediately before utility code runs.
- **No secret or PII leakage:** No production utility emits raw credentials to `stdout` and no `read-env-*` utility declares a `secret:*` capability; a pipeline whose final output carries `restricted` taint is blocked from returning `stdout` to the agent, `restricted` data is hard-blocked from entering any `network: true` utility lacking `"accepts_restricted": true`, and `restricted` intermediate payloads do not appear in logs or traces.
- **Fast human review:** An engineer with no prior context on the requesting agent's session can inspect a candidate utility and its `manifest.json` and state its exact blast radius in under 2 minutes.
- **Non-widening growth:** When a second resource is needed (e.g., a second env var), a new independently verified utility is added rather than a resource-selecting flag being added to an existing utility.
- **Composable auditability:** A 3-step verified pipeline executes end-to-end, aborts cleanly on a mid-pipeline failure (`pipefail`), and produces an audit record naming the caller agent ID and every utility version and `sha256` executed.

Fenririx is failing when:

- Any production utility accepts a runtime argument that selects an arbitrary target resource (`--env`, `--path`, `--url`, `--query`).
- An AI agent can promote a utility to production without passing the verification gate.
- A utility emits a raw credential to `stdout`, or a `restricted` pipeline output is returned directly to an agent without a verified declassifier.
- A utility executes without verifying a signed caller token, or utility manifests hardcode individual `agent_id`s at scale instead of roles.
- Utilities mix diagnostic logs into `stdout` or exit `0` on failure.
- Agents regularly bypass the registry using a fallback shell or generic scripting tool.

---

## Scope

This capsule defines the core architectural concept of **Fenririx**: the probabilistically deterministic model, its security and design boundaries, the utility authoring-to-verification lifecycle, and the minimum v0 utility/manifest/runner interface contract.

It does **not** cover:
- Implementation language choices for the runner or utilities (e.g., Go, Rust, Python, TypeScript).
- Low-level OS isolation mechanisms (e.g., seccomp, Landlock, WebAssembly/WASI) used to enforce manifest capabilities.
- Advanced multi-utility composition policy rules beyond the v0 `restricted` taint and `accepts_restricted` gate.
- The upstream agent orchestration or prompt layer that decides which pipelines to invoke.

Those belong in dedicated downstream capsules once designed (e.g., `FENRIRIX_RUNNER_CONTEXT.md`, `FENRIRIX_VERIFICATION_CONTEXT.md`, `FENRIRIX_POLICY_CONTEXT.md`).

---

**Format:** https://contextcapsules.com/v2/CONTEXT_CAPSULES.md
**Sensitivity:** Public
**Status:** Active
**Owner:** Joe Mathews
**Updated:** 18 Dec 2026
**References:** None (root capsule for Fenririx)
**Licence:** CC BY 4.0 - https://creativecommons.org/licenses/by/4.0/
**Copyright:** Joe Mathews, 2026

**Lineage:**
- **Dec 2026 (v1):** Initial Context Capsule created by Joe Mathews for Fenririx - defining the probabilistically deterministic agent execution model, single-purpose verified UNIX-style utilities, NDJSON pipeline contract, credential/taint boundaries, bilateral agent-utility authorisation, and baseline calibration.
