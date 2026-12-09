# NodeBenchBoilerplate — Agent Requirement Document
**Classification:** Deterministic starter and verification tooling, not a deployed agent. **Owner:** template maintainer; adopter reviews loaded tools and their authority.

**Source snapshot:** [`876ff029a1ea`](https://github.com/HomenShum/NodeBenchBoilerplate/commit/876ff029a1eac06689eaf5ddb2db6be967f07853) on `master`.

## 1. Need, baseline and scope
Give a developer or coding-agent operator a small TypeScript project with a reproducible local Model Context Protocol (MCP) connection and verifiable build/test/lint gates. Baseline: hand-copy a starter and rely on package presence, a greeting or a model's report about tool availability. Compare clean-install setup time, time to first verified handshake and faulty-install detection. The project factory is NodeKit, not this repo. Source does not claim a model, generated app, remote service, provider, or all loaded tools are verified.

## 2. Triggers, contracts and authority
- Trigger is developer-run `npm ci`/build, an MCP host configured against this workspace, or `npm run verify:mcp`; the starter prints a greeting only.
- `.mcp.json` starts the local locked CLI over stdio with core tools and embeddings off. A missing executable fails; do not fetch a replacement. Native SQLite is required for persistent proof.
- Tool inventory is capability discovery, not permission or execution proof. Quality gates summarize supplied evidence and cannot approve a release. Use isolated temp profile/DB and owned PNG, not real user data.
- Broader presets or provider features require separately scoped setup. Runtime exposure is local stdio, not an HTTP server.

## 3. Architecture and proof path
```mermaid
flowchart LR
  D["Developer"] --> A["Compiled greeting"]
  H["MCP host"] --> M["Locked local MCP CLI / stdio"]
  V["Protocol verifier"] --> M
  M --> S["Native SQLite in isolated proof lane"]
  M --> I["Actual image tool with owned fixture"]
```
```mermaid
sequenceDiagram
  participant V as Verifier
  participant M as Child MCP server
  participant D as Isolated SQLite
  V->>M: Initialize and enumerate live schemas
  V->>M: Send supported and malformed inputs
  M->>D: Insert and read record
  V->>M: EOF then restart
  M-->>V: Reopen data and return protocol result
```
```mermaid
flowchart TD
  A["Run verification"] --> B{"Local runtime present?"}
  B -- No --> C["Fail without fallback download"]
  B -- Yes --> D{"Protocol, byte and SQL assertions pass?"}
  D -- No --> E["Retain failures and raw records"]
  D -- Yes --> F["Bounded local proof; inspect CI/platform separately"]
```

## 4. Acceptance, evidence and sustain
- `npm ci`, `npm run build`, compiled greeting, `npm test`, lint, `npm run verify:mcp`. Validate real initialization, unsupported request, concurrent/repeated read, EOF/restart, SQLite reopen, exact owned output image pixels and malformed input followed by recovery.
- Published September 8 Windows evidence: 33 protocol/storage/image checks, exact local lock, no model calls. Independent acceptance target: current-commit Linux Node 20/22 matrix and one actual adopter host handshake. A body-level image rejection with success envelope is an open upstream limit, not redeemed by pixel checks.
- On failure, preserve prior receipts; do not record an upstream success that contradicts its payload. Roll back a broken entry point or lockfile rather than disabling checks. Monitor compatibility with supported Node floors, package drift and profile isolation. No runs or release actions on this documentation change.

## 5. Source register
[README](../README.md), [handoff and proof history](../HANDOFF.md), [actual startup](../src/index.ts), [stdio config](../.mcp.json), [verifier](../scripts/verify-mcp.mjs), [scripts and tool dependencies](../package.json); [Anthropic ARD playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents).
