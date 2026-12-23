# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Storage owns scoped immutable byte custody, staged transfer, admission reservations, verification, technical usage, durable evidence, restriction, disposal and isolated logical recovery. Sources own business metadata, eligibility, access and lifecycle decisions. Infrastructure owns provisioning, independent snapshots and secrets. Implement the target Files v2 contract, not the historical code or examples. Keep the core framework-independent, provider-neutral and server-only; Nuxt and the operator workspace are optional.

Do not invent provider contracts, weaken qualified authority/time, replace uncertainty with success or release capacity without verified evidence. Implement only documented interfaces. Maintain declarations, the owner relational schema and migrations, storage register, native help and en-GB messages. Verify independent Files consumer, source commit/release, provider and scoped operational acceptance at the applicable gates. Never read another artefact implementation or introduce a host adapter to reproduce Storage responsibilities.

This repository currently contains a legacy implementation. The target is not implemented or accepted. Obtain authorisation before production changes, toolchain synchronisation, builds, tests, CI or merge. Reconcile the owner-side provider and consumer issues in CONTRACT.md before enabling relevant modes.
