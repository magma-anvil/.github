# vulcanic-anvil

Purpose: be a lightweight engineering organization focused on building a practical, high-performance software ecosystem.

Pillars
- Performance: prefer solutions with predictable, low-overhead runtime behavior.
- Simplicity: reduce cognitive and operational overhead; prefer clear, auditable designs.
- Applicability of engineering: choose languages, patterns and tools that fit the problem and enable pragmatic delivery.

What we do
- Provide organization-level tooling and workflows to make creating, reviewing and implementing RFCs reliable and repeatable.
- Maintain small, reusable workflow building blocks in this repository (`.github`) so target repositories only need thin wrappers.
- Offer a bootstrap helper to create new repositories pre-configured to participate in RFC-driven development.

How we enforce it
- RFCs are the source of truth for cross-repo architecture changes. Approvals and lifecycle transitions are automated by the rfcs orchestrator.
- Organization secrets (eg. `ORG_GITHUB_TOKEN`) and organization rulesets are preferred to scale safely.

Keep it simple: this README intentionally stays short. See the `rfcs` repository for the RFC process and templates.
