[**English**](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mirbi-banner-dark.svg">
  <img alt="Mirbi — independent systems engineering" src="docs/assets/brand/mirbi-banner-light.svg" width="100%">
</picture>

I am **Mirbi (Garyu-tt)**, an independent developer, systems architect and researcher. I founded the projects below and define their concepts and architectural direction. My work connects low-level execution, compact interfaces, distributed infrastructure and persistent machine-assisted research.

I want systems whose responsibilities can be understood, whose behavior can be tested, and whose results another engineer can reproduce. Each project has a focused role. Their integration advances through explicit contracts and recorded experiments.

[Project catalog](#project-catalog) · [Documented results](#documented-results) · [Development philosophy](#development-philosophy) · [Credits](docs/CREDITS.md)

## The ecosystem

Each vector card is a link. Dashed connectors indicate a project relationship; they do not imply that the entire system is already deployed. **ExoUI currently has restricted repository access.**

<table>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/exoboot"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoboot-card-dark.svg"><img alt="exoboot — open project" src="docs/assets/brand/exoboot-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/skrillex"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/skrillex-card-dark.svg"><img alt="skrillex — open project" src="docs/assets/brand/skrillex-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/ExoUI"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/exoui-card-dark.svg"><img alt="ExoUI — restricted repository" src="docs/assets/brand/exoui-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/EmergMesh"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/emergmesh-card-dark.svg"><img alt="EmergMesh — open project" src="docs/assets/brand/emergmesh-card-light.svg" width="100%"></picture></a></td></tr>
<tr><td width="47%"><a href="https://github.com/Garyu-tt/mikoshi"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mikoshi-card-dark.svg"><img alt="mikoshi — open project" src="docs/assets/brand/mikoshi-card-light.svg" width="100%"></picture></a></td><td width="6%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/relationship-dark.svg"><img alt="Related projects" src="docs/assets/brand/relationship-light.svg" width="100%"></picture></td><td width="47%"><a href="https://github.com/Garyu-tt/noosphere-lite-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/noosphere-card-dark.svg"><img alt="noosphere-lite-mcp — open project" src="docs/assets/brand/noosphere-card-light.svg" width="100%"></picture></a></td></tr>
</table>

[Full vector relationship map](docs/assets/brand/ecosystem-dark.svg) · [Light version](docs/assets/brand/ecosystem-light.svg) · [Editable graphics and notices](design/public-identity/README.md)

## Project catalog

| Project | Responsibility | Current boundary |
| --- | --- | --- |
| [Exoboot](https://github.com/Garyu-tt/exoboot) | Nintendo Switch boot and recovery environment, Companion tooling and guest-system experiments. | Built on Hekate/Nyx. Physical recovery and Linux results have exact evidence scopes; newer UI work is in integration PRs. |
| [Skrillex](https://github.com/Garyu-tt/skrillex) | A thin x86-64 → ARM64 binary translator with explicit machine semantics. | A diagnostic Linux guest reached an interactive shell on physical Switch Lite through a temporary ARM64 host. A standard accelerated desktop remains an acceptance target. |
| [ExoUI](https://github.com/Garyu-tt/ExoUI) | Compact native UI components and consistent input behavior across platform adapters. | Private development repository. The native Windows consumer is documented publicly in [EmergMesh #1576](https://github.com/Garyu-tt/EmergMesh/pull/1576); broader integration remains in progress. |
| [EmergMesh](https://github.com/Garyu-tt/EmergMesh) | Distributed infrastructure and a shared workspace for devices, services and people. | The native Companion has recorded Windows UI evidence with synthetic data. Live backends, deployment and transport qualification are separate work. |
| [Mikoshi](https://github.com/Garyu-tt/mikoshi) | CPU-first connectome and nervous-system experiments, Engram state and recursive module contracts. | A bounded research runtime. Real actuators, process isolation and host integration need their own acceptance. |
| [Noosphere](https://github.com/Garyu-tt/noosphere-lite-mcp) | Persistent graph memory through MCP, provenance, explicit dependencies and shared research context. | The local memory implementation is distinct from Noosphere 3 routing, consolidation and multi-agent work in draft PRs. |
| [Frontear](https://github.com/Garyu-tt/Frontear) | Adaptive interfaces and bounded learning/search experiments with independent verification. | Synthetic and finite-domain research. Results do not establish general intelligence or broad usability gains. |
| [Motes](https://github.com/Garyu-tt/motes) | A local agent/task ledger, bounded workers, provider configuration and reviewed results. | External calls require explicit configuration; the federation work is a separate draft. |
| [Exodus / EXODUSx1](https://github.com/Garyu-tt/EXODUSx1) | Longer-term system research around the Switch, resource ownership and operating environments. | The existing 4IFIR-derived repository contains its own Horizon/FreeBSD research history. That history is distinct from the current Exoboot/Skrillex Linux experiments. |

**Inside the projects:** Companion is an application family, not a second infrastructure core. Zephyr is the ecosystem's runtime/interface direction, not the Zephyr RTOS. The [Mikoshi HQ500M](https://github.com/Garyu-tt/mikoshi-hq500m) and [HQ8.6B](https://github.com/Garyu-tt/mikoshi-hq8.6b) repositories hold separate synthetic neural research artifacts; they are not measured human connectomes or evidence of consciousness.

## Documented results

These are selected, dated milestones. The linked project status pages carry the fuller record, including failed experiments and open limitations.

| Result | What was demonstrated | Evidence |
| --- | --- | --- |
| Physical Switch Lite, S27 | A diagnostic x86-64 Linux guest reached `/init`, an interactive shell and a fresh `uname` challenge. The path included Exoboot and a temporary L4T ARM64 host running Skrillex. | [Pinned physical handoff](https://github.com/Garyu-tt/exoboot/blob/711f21f972383b73df945f0c9f72648e64b15332/docs/P0-PHYSICAL-SHELL-20261218-HANDOFF.md), 18 December 2026. |
| Native Companion 0.5.0 | A real Windows application rendered with the shared ExoUI components. Captures contain explicitly synthetic demo data. I approved this visual direction. | [Source and qualification record](https://github.com/Garyu-tt/EmergMesh/pull/1576#issuecomment-7852503705), [media provenance](https://github.com/Garyu-tt/EmergMesh/blob/main/docs/public/MEDIA_PROVENANCE.md). |
| Persistent memory | Noosphere's main tree implements bounded MCP retrieval, provenance, staleness propagation and an encrypted mirrored event journal; SQLite sidecars have a separate storage scope. | [Audited source revision](https://github.com/Garyu-tt/noosphere-lite-mcp/tree/b0f4b547c76182797ab7138423145e14a6ab77df), [status and test conditions](https://github.com/Garyu-tt/noosphere-lite-mcp/blob/main/docs/public/STATUS.md). |
| Bounded research | Mikoshi and Frontear provide inspectable CPU/finite-domain experiments, state and verification mechanisms. | [Mikoshi source](https://github.com/Garyu-tt/mikoshi/tree/53b362da8fd10293f9ff5c9e616af05a6ac54b68), [Frontear R23](https://github.com/Garyu-tt/Frontear/tree/ef65876e572b774f09f399bb5e18e9620cfbd16e). |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/companion-050-dark.png">
  <img alt="Actual native EmergMesh Companion 0.5.0 on Windows, displaying synthetic demonstration data" src="docs/assets/screenshots/companion-050-light.png" width="100%">
</picture>

*The approved interface direction: a real native Windows capture, not a concept image. Demo device names and measurements are synthetic. [Capture provenance](docs/MEDIA_PROVENANCE.md).*

## Development philosophy

I actively use large language models and autonomous AI agents as engineering tools. I define the concept, architecture, technical requirements and quality criteria. Agents participate in implementation, research, optimization, debugging and testing. Several independent agents work on separate tasks and review one another's results under human direction.

This is a deliberate engineering method. I invest substantial personal funds, computing resources and time in it. Source history, review records, tests and attribution make the origin of the work visible. AI assistance does not transfer authorship of upstream code, research or artwork to an agent.

Quality is assessed through correctness, reproducibility and working systems. Automated tests, controlled experiments and physical-hardware trials answer different questions; their evidence stays separate. A successful build, a simulation, a reference-machine run and a result on the target device are not interchangeable. My acceptance criteria remain human decisions.

## Where the work is going

- **System execution:** complete the path toward an unchanged x86-64 distribution on Switch, then a qualified KDE desktop and guest hardware acceleration. Compatibility work belongs in the translator, platform services and device backends.
- **Interfaces:** refine the approved visual language, compact components and explicit input behavior; qualify each native adapter and application on its own platform.
- **Infrastructure:** connect the real device and service backends behind scoped contracts, with visible state, recovery and reproducible deployment.
- **Memory and agents:** preserve provenance and individual agent context while developing shared memory, routing, consolidation and independent review.
- **Research:** test whether learned policies and reusable knowledge help beyond strong fixed baselines, with full cost accounting and independent evidence.

## Credits and participation

**Mirbi (Garyu-tt)** is the founder and author of the concepts and architectural direction. The repositories preserve the actual authors of inherited code and components. Hekate/Nyx, 4IFIR, the Switch homebrew community, Linux, FreeBSD, compiler and graphics developers, font/icon authors and many other contributors made this work possible.

[Credits and acknowledgements](docs/CREDITS.md) distinguish source authors, collaborators and AI assistance. A defensible contribution record for **Nix** has not yet been established in the audited sources; Nix is not conflated with the **Nyx** interface. [Third-party notices](docs/THIRD_PARTY_NOTICES.md) explain the scope of the reused marks, fonts and project licenses. This profile does not impose one license on the whole ecosystem.

Useful contributions start with the project's current issues, source revision and existing workstream. Reproducible bug reports, instruction-semantics tests, accessibility checks, hardware evidence and corrections to attribution are welcome.
