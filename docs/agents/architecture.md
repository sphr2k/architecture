# Architecture and decision documentation

Code, schemas, configuration and generated artifacts own mechanically discoverable facts; link rather than duplicate. Architecture explains non-obvious responsibility, trust boundaries, data/control flows, lifecycle, invariants, failure and recovery. ADRs record consequential decisions, context, alternatives, tradeoffs, consequences and supersession; routine fixes and pin changes do not need ADRs.

architecture owns cross-repository architecture and ADRs. Component repos own local APIs, contracts, implementation documentation and decisions; reference cross-repo ADRs where access permits, and document public interface constraints locally without disclosing private material. GitLab independently owns actual Forge deployment, authorization and release policy. An infra ADR cannot grant access or change that authority.

Before implementation read relevant docs/ADRs and actual source; identify contested assumptions. Before completion compare diff/tests/safe runtime observation to acceptance, update affected contracts/ADRs only when material semantics change, and distinguish intended, implemented and observed behavior. Keep unresolved evidence gates in the owning issue. Do not create mandatory empty doc edits or duplicate architecture.
