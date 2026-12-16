# Friday

Friday is an independent, cloud-hosted, persistent multimodal personal
intelligence system. One central intelligence, one user-facing personality,
one governed shared memory — delivered through a conversation-first client.

This repository is the home of Friday's architecture, implementation and
operations. Friday has its own product identity and is not a rename, fork
or re-skin of any other project.

## Non-negotiables

- All production inference, memory, databases, storage, indexing,
  background jobs, browser/code execution and simulation workloads run in
  cloud infrastructure.
- The Mac is a client, never the host. No Mac-local AI, database,
  persistent memory, indexing, daemon, code execution or simulation.
- Consequential actions require explicit approval unless covered by a
  narrowly scoped user-authorized policy.
- All actions are attributable, auditable, cancellable and
  permission-scoped.
- No paid resource, billing-capable provider, plan upgrade or spending
  without explicit owner approval and verified hard spending controls.
- Simulation is executable computation, not diagrams or animations.
- Tap-to-talk is supported. Wake-word activation is out of scope until
  proven by implementation.

See [MISSION.md](MISSION.md) for the product mission and
[AGENTS.md](AGENTS.md) for the engineering invariants every agent working
in this repository must obey.
