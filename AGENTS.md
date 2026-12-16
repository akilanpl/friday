# AGENTS.md — Friday Mission Control invariants

Every agent working in this repository obeys these invariants. They are
non-negotiable and override convenience, velocity and prior art.

## 1. Identity and independence

- Friday is an independent product with its own architecture, repository,
  identity and interface.
- Do not import the identity, branding, personality or UX of any other
  project. Do not copy source code from other projects without an
  explicit, recorded licence clearance.

## 2. Cloud-only execution

- Production inference, memory, databases, storage, indexing, background
  jobs, browser/code execution and simulation run in cloud infrastructure.
- Never build features that depend on Mac-local AI, databases, daemons,
  persistent memory, indexing, code execution or simulation.
- Local machines and laptops are clients and dev conveniences only.

## 3. Trust, approvals and audit

- Consequential actions require explicit approval unless covered by a
  narrowly scoped user-authorized policy.
- Every action is attributable, auditable, cancellable and
  permission-scoped. Append-only audit; no silent mutation.
- Least-privilege tool scopes. Secrets live in a secret manager, never in
  code, logs or chat. Redact by default.

## 4. Spending discipline

- No paid resource, billing-capable provider, plan upgrade or spending
  without explicit owner approval and verified hard spending controls.
- Included quotas are a preference, never a guarantee. A budget alert is
  not a hard stop.

## 5. Evidence discipline

- Distinguish implemented, tested, live-verified, partial, planned and
  unknown. README claims, diagram boxes and skill titles prove nothing.
- Architecture decisions are proposed until the product owner approves
  them. Record ADRs for consequential choices.

## 6. Simulation honesty

- Simulation is executable computation with versioned specifications,
  seeded deterministic execution and replayable experiments.
- Visualizations illustrate results; they are not simulations.
- Wake-word activation stays out of scope until proven by implementation.
  Tap-to-talk is the supported voice interface.
