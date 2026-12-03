<!-- SPDX-License-Identifier: Apache-2.0 -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/brand/officina-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/brand/officina-lockup.svg" alt="Officina SDV" width="360">
  </picture>
</p>

# Officina SDV

**The open-source, on-premises software factory for the Software-Defined Vehicle.**

*Officina* is Latin and Italian for "workshop": the place where a vehicle is built, tuned, repaired and checked before it goes on the road. Officina SDV does that job for vehicle software.

The industry is converging on shared open-source vehicle software: **Eclipse S-CORE** as the middleware and **X-Verse** as the co-simulation environment. Officina SDV is the factory around that software. It builds it, tests it in simulation and on real hardware, and keeps the proof that it works. It runs in your own data centre, next to your test lab, and you work with it from GitHub.

> **Status — 3 December 2026:** Officina SDV is under development. The lab foundation has been validated as a proof of concept; job submission is in progress. The delivery tables below distinguish completed work from remaining capabilities. The architecture and capability descriptions elsewhere on this page describe the intended platform, not a released feature set.

---

## Delivery checklist

One row per feature, grouped by delivery area. Status applies to the whole feature within its stated scope.

**Status key:** ✅ Complete (lab PoC) · 🚧 In progress · 📝 Preparation only · ⬜ Pending

A completed proof of concept does not establish production readiness. Preparation does not mean the build or runtime has been verified. Later features and target extensions remain provisional, with no committed delivery dates.

[MVP Hackathon](#mvp-hackathon) · [Additional MVP capabilities](#additional-mvp-capabilities) · [Core platform](#core-platform) · [Builds, virtual targets and developer tools](#builds-virtual-targets-and-developer-tools) · [Simulation](#simulation) · [Benches, collaboration and release](#benches-collaboration-and-release) · [Reference cockpit and target extensions](#reference-cockpit-and-target-extensions)

### MVP Hackathon

The demonstration connects GitHub, the on-premises factory, X-Verse/CARLA and a selected S-CORE cruise-control component on direct QNX on Raspberry Pi 5. Target outputs are initially captured for comparison with the simulation. Android Automotive and the safety-display cockpit belong to the post-hackathon programme. The features below contribute to the demonstration; their full capabilities may extend beyond the hackathon slice.

**Responsibilities:** Frederico owns the physical target: Raspberry Pi, QNX, the S-CORE application build, bench integration and physical execution. Jefferson owns the virtual environment: X-Verse/CARLA, scenarios, comparison, evidence and visualization. Frederico completes the platform work already in progress; Jefferson integrates the virtual workloads and GitHub workflow. Each owner hands working increments to the other for review and integration testing.

| Feature | Owner → reviewer | Status | Deliverables |
|---|---|---|---|
| **Lab platform** | Frederico → Jefferson | ✅ Complete (lab PoC) | ✓ Deploy the lab platform and its core services: identity, secrets, registry, workflow engine, GitOps and object storage.<br>✓ Apply pinned platform configuration through the deployer and GitOps.<br>✓ Complete a lab deployment with all 16 smoke checks passing and its installation evidence stored.<br>✓ Integrate the lab foundation into the development branch. |
| **Job submission** | Frederico → Jefferson | 🚧 In progress | Submit a workflow through officina-switchboard and the CLI, with identity and role checks, status, a bounded log tail and a write-once run record. Initial implementation is underway; live validation and integration remain. |
| **GitHub relay** | Jefferson → Frederico | ⬜ Pending | Connect GitHub through an outbound-only relay and ephemeral runners, returning workflow results to the required check. |
| **Build and test lanes** | Jefferson → Frederico | ⬜ Pending | Add build and test lanes for S-CORE and the vehicle controller, with signed container images. |
| **Bench worker** | Frederico → Jefferson | ⬜ Pending | Add an isolated bench worker with one run at a time and recorded execution identity. |
| **X-Verse scenario hosting** | Jefferson → Frederico | ⬜ Pending | Host the pinned X-Verse stack and a headless driving scenario on the bench worker. |
| **Evidence ledger — initial capabilities** | Jefferson → Frederico | ⬜ Pending | Provide evidence queries and reports linking requirements, tests, results, artefact digests and bench identity. |
| **Cruise-control safety scenarios** | Jefferson → Frederico | ⬜ Pending | Validate cruise-control safety scenarios, timing limits and deliberately incorrect fixes. |
| **Run dashboards** | Jefferson → Frederico | ⬜ Pending | Show per-run vehicle signals and bench status in dashboards. |
| **S-CORE application build for QNX** | Frederico → Jefferson | 📝 Preparation only | Build the selected application and S-CORE middleware for QNX with reproducible evidence. |
| **QNX board bring-up** | Frederico → Jefferson | ⬜ Pending | • Run a minimal QNX application on the physical board.<br>• Bring up and validate the board, operating system and radar payload on the supported hardware configuration. |
| **Connected scenario and target comparison** | Frederico → Jefferson | ⬜ Pending | • Connect simulation clock, speed, speed adjustment and cruise engagement to the selected application on QNX.<br>• Capture target speed, acceleration request and cancel outputs, and compare them with the simulation.<br>• Inject radar-data loss and record the observed target and scenario behavior. |
| **Hackathon demonstration** | Jefferson → Frederico | ⬜ Pending | • Complete the end-to-end demonstration and MVP acceptance checks.<br>• Record the commit-to-result workflow and publish reproducible demonstration instructions and video. |

#### Development and integration plan

Each developer works in a separate clone on their own computer. Share permitted source, interface fixtures and reproducible instructions through Git. Each machine keeps its own credentials, local state and runtime configuration.

| Stage | Frederico — physical | Jefferson — virtual | Joint checkpoint |
|---|---|---|---|
| Common baseline | Record the platform checkpoint and QNX/board prerequisites. | Record the simulation baseline and local machine capabilities. | Agree the exact source baseline and signal/result interfaces. |
| Independent delivery | Complete current job-submission validation; prepare the bench and admitted QNX build/boot path. | Reproduce the virtual scenario; prepare relay integration and labelled input/output fixtures. | Both sides run independently with recorded results. |
| First integration | Capture real target inputs and outputs; verify bench execution. | Connect the workflow, scenario producer and result return. | Test the commit-to-workflow path and the virtual-to-physical signal path. |
| Fault and evidence | Execute nominal and fault cases on the board; fix target-side defects. | Compare observations, record evidence and show the run verdict. | Review the same run identities and approved acceptance criteria. |
| Demonstration | Reproduce the accepted build and physical deployment. | Reproduce the virtual run and assemble instructions and video. | Repeat the complete commit-to-result demonstration. |

**For every delivery:** the author publishes a feature branch and opens a pull request with exact revisions, reproduction commands and observed results. The other person tests that revision against the shared baseline. To combine both unfinished contributions, use a temporary local integration branch; keep each feature's delivery separate. After fixes and peer review, squash-merge the feature PR into `development`, update both local baselines and rerun affected integration checks.

Frederico executes tests requiring the physical board. Jefferson reviews those results and runs portable interface checks locally; this does not count as a second physical run. Label fixtures and replay explicitly. Hardware, toolchain and machine-capacity prerequisites must be verified before their corresponding runs. No connection between the two personal computers is assumed; a distributed live run needs an agreed network and timing setup.

### Additional MVP capabilities

These complete the broader MVP beyond the focused hackathon demonstration.

| Feature | Status | Deliverables |
|---|---|---|
| **Complete workflow API and CLI** | ⬜ Pending | Complete the workflow API and CLI: discovery, filtering, logs, cancellation, deletion, artefacts and capacity admission. |
| **Complete GitHub relay** | ⬜ Pending | Complete GitHub integration: webhook mode, protected checks, account linking and adapter support. |
| **Physical Raspberry Pi bench** | ⬜ Pending | Connect the physical Raspberry Pi bench, with reservations and health checks. |
| **Signed supplier delivery** | ⬜ Pending | Demonstrate signed supplier delivery, verification, replay and rejection of tampered images. |

### Core platform

| Feature | Status | Deliverables |
|---|---|---|
| **Mod system** | ⬜ Pending | Manage mods, dependencies, pinned revisions and private extensions. |
| **Developer portal** | ⬜ Pending | Deliver the developer portal with tools, administration and per-mod pages. |
| **Storage and shared templates** | ⬜ Pending | Provide per-user storage, additional storage classes and shared workflow templates. |
| **Secrets and identity** | ⬜ Pending | Complete secrets and identity management, directory federation, MFA and short-lived access. |
| **Teardown and upgrades** | ⬜ Pending | Support ordered teardown and verified upgrades while preserving evidence and keys. |
| **Tenants and sub-environments** | ⬜ Pending | Isolate tenants and sub-environments with their own quotas and configuration. |
| **Air-gap and mirrors** | ⬜ Pending | Support offline mirrors, transfer bundles and air-gapped installation. |
| **Availability and backup** | ⬜ Pending | Validate high availability, backups and disaster recovery. |
| **Observability** | ⬜ Pending | Deliver platform metrics, logs, traces, dashboards and alert routing. |

### Builds, virtual targets and developer tools

| Feature | Status | Deliverables |
|---|---|---|
| **S-CORE multi-target builds** | ⬜ Pending | Build S-CORE across supported operating systems and architectures with pinned toolchains. |
| **Build acceleration** | ⬜ Pending | Provide shared build caching and remote execution with trust separation. |
| **Virtual ECUs** | ⬜ Pending | Run virtual ECUs and persistent developer shells, including consoles and multi-ECU networks. |
| **Integration tests** | ⬜ Pending | Run integration tests on containers and virtual targets, preserving diagnostic artefacts. |
| **Integration and promotion** | ⬜ Pending | Automate integration and promotion of known-good module sets and system images. |
| **Quality gates** | ⬜ Pending | Enforce static analysis, coverage, dependency licensing and documentation checks. |
| **Release bundles** | ⬜ Pending | Publish signed release bundles with source revisions, SBOMs and provenance. |
| **Evidence ledger — complete capabilities** | ⬜ Pending | Complete evidence aggregation, retention and assessor exports. |
| **AI-assisted failure review** | ⬜ Pending | Provide self-hosted AI-assisted failure review. |
| **Developer workspaces** | ⬜ Pending | Deliver browser workspaces integrated with caches, mirrors and virtual targets. |

### Simulation

| Feature | Status | Deliverables |
|---|---|---|
| **X-Verse platform hosting** | ⬜ Pending | Host multi-tenant X-Verse simulation services with resource admission and isolated FMU execution. |
| **Scenario operations** | ⬜ Pending | Support scenario execution, parameter sweeps, replay, import, pause, resume and abort. |
| **S-CORE in the loop** | ⬜ Pending | Connect S-CORE virtual ECUs to scenarios over automotive interfaces. |
| **Deterministic runs and telemetry** | ⬜ Pending | Validate deterministic execution and rebuilds, with telemetry tied to simulation time and run identity. |

### Benches, collaboration and release

| Feature | Status | Deliverables |
|---|---|---|
| **Benches at scale** | ⬜ Pending | Scale bench inventory, reservations, bus gateways and time synchronization. |
| **Remote consoles** | ⬜ Pending | Provide remote consoles, port forwarding and signed flashing. |
| **Optional integrations** | ⬜ Pending | Add optional automotive tooling integrations. |
| **Multi-installation deliveries** | ⬜ Pending | Exchange protected deliveries and evidence between separate installations. |
| **AI and IDE gateway** | ⬜ Pending | Provide an authenticated gateway for AI agents and IDEs. |
| **Mod ecosystem and documentation** | ⬜ Pending | Publish mod scaffolding, a mod registry and complete user documentation. |
| **Conformance and release readiness** | ⬜ Pending | • Complete deployment conformance, penetration testing, recovery drills and release readiness.<br>• Complete production security hardening and release qualification. |

### Reference cockpit and target extensions

These post-hackathon extensions depend on supported hardware, toolchains and licences. They are planned capabilities, not delivered functionality. The initial QNX board and selected-application build are listed under MVP Hackathon above.

| Feature | Status | Deliverables |
|---|---|---|
| **Target profiles** | ⬜ Pending | Validate deployment profiles and prevent development settings from entering release evidence. |
| **QNX board and hypervisor capability** | ⬜ Pending | Verify QNX board, operating-system and hypervisor support for each selected target. |
| **QNX CI eligibility** | ⬜ Pending | Verify QNX toolchain and CI licence eligibility. |
| **Zenoh messaging security** | ⬜ Pending | Validate authenticated simulation messaging and access controls. |
| **SIL Kit participant isolation** | ⬜ Pending | Validate isolation between simulation participants and runs. |
| **Merge-candidate trust** | ⬜ Pending | Validate trust boundaries for mixed-origin merge candidates. |
| **Reference cockpit launch** | ⬜ Pending | Launch the reference Android safety-display environment from pinned inputs. |
| **Cockpit signal feed** | ⬜ Pending | Feed recorded and live vehicle signals into the display. |
| **Radar board path** | ⬜ Pending | Run the radar data path on the QNX board. |
| **Radar supervision** | ⬜ Pending | Supervise and recover the radar process within validated timing limits. |
| **Display verdict** | ⬜ Pending | Verify display output using independent visual observations. |
| **Display freshness** | ⬜ Pending | Measure stale-data detection and removal from the display. |
| **Radar freshness** | ⬜ Pending | Implement and validate the radar freshness state machine. |
| **Bench network isolation** | ⬜ Pending | Isolate bench connectivity for each lease. |
| **Radar-to-display integration** | ⬜ Pending | Validate the complete radar-to-display path across physical and virtual targets. |
| **QNX guest watchdog** | ⬜ Pending | Recover a failed guest without interrupting the safety function on supported hardware. |
| **Virtual and physical QNX parity** | ⬜ Pending | Compare functional results between virtual and physical QNX targets. |
| **Nested QNX targets** | ⬜ Pending | Validate nested virtual targets and their measurement limits. |
| **Infotainment and safety-display isolation** | ⬜ Pending | Verify that infotainment faults do not disrupt the safety display. |
| **Cuttlefish workloads** | ⬜ Pending | Run Cuttlefish as an isolated platform workload. |
| **Android source mirrors** | ⬜ Pending | Mirror and pin Android sources internally. |
| **Safety-display builds** | ⬜ Pending | Rebuild the safety-display environment from recorded inputs. |
| **Android signing** | ⬜ Pending | Sign and verify Android images with protected keys. |
| **Run media streaming** | ⬜ Pending | Stream live run media with per-user authorization. |
| **Live run timeline** | ⬜ Pending | Present a live timeline connecting signals, events and verdicts. |
| **Run replay** | ⬜ Pending | Replay synchronized run media and evidence. |
| **Bench status view** | ⬜ Pending | Show live bench availability and health alongside the run. |
| **Reference cockpit publication** | ⬜ Pending | Publish a reproducible reference-cockpit example. |

## Why Officina SDV

Every OEM and Tier-1 that adopts S-CORE has to build the same factory: the same build farm, the same test rigs, the same evidence plumbing. That costs a lot and gives no one an advantage over anyone else.

| Today | With Officina SDV |
|---|---|
| Each company builds and maintains its own CI, simulation and HiL tooling | One open platform, shared and maintained in the open |
| Simulation and bench tests are separate lab activities, run by hand | Simulation and real ECUs run on every pull request |
| Safety evidence is collected by hand before an audit | Evidence is recorded automatically by every pipeline, in write-once storage |
| Cloud factories target one OS, one cloud and one company | On-prem, open APIs, built for collaboration between OEMs and Tier-1s |

## Two things, kept apart

| | The factory: **Officina SDV** | The reference car: **officina-showroom** |
|---|---|---|
| What it is | An on-premises platform on Kubernetes. It takes a pull request, builds, starts virtual targets or leases a bench, runs scenarios, gives a verdict and stores the evidence | A sample cockpit that the factory builds and tests end to end. It combines QNX (safety), Eclipse S-CORE (middleware), AOSP Display Safety (the cluster) and X-Verse (the simulated world) |
| What it knows | How to *build and test* automotive software. There is nothing automotive inside it | How a mixed-criticality cockpit reacts when a sensor goes stale or a domain hangs |
| What you do with it | Install it once, next to your lab | Use it as a starting point, then swap it for your own software. The factory stays the same |

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/platform-layers-dark.svg">
    <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/platform-layers.svg" alt="Officina SDV platform layers: entry, core, mods, infrastructure and targets">
  </picture>
</p>

Top to bottom: who uses it, the core that receives and runs every job, the mods that know each software stack, the on-premises infrastructure, and the targets where the software under test runs. The core and the infrastructure are the same for everyone. Everything stack-specific is a mod.

## What a pull request goes through

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/pull-request-flow-dark.svg">
    <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/pull-request-flow.svg" alt="A pull request goes through officina-relay, officina-switchboard and Argo, runs on rungs R0 to R4, and its results go to the write-once ledger">
  </picture>
</p>

1. A developer opens a pull request on GitHub. **officina-relay**, inside your cluster, picks up the event over an outbound connection. No inbound firewall port is needed.
2. **officina-switchboard** checks who the person is and whether they may run that workflow. Pull requests from forks get no secrets and no bench.
3. **Argo** creates the workflow from a mod's template, and **Kueue** admits it when capacity and, for QNX, a licence are free.
4. The change climbs the **shift-left ladder**: build and unit tests on every push (R0), one virtual ECU on every pull request (R1), software in the loop with X-Verse (R2), mixed-criticality virtual targets (R3), and the real bench only for merge candidates (R4).
5. **officina-ledger** records requirement → scenario → rung → result → exact versions, with an attestation per step, in storage that cannot be changed afterwards.
6. The pull request gets one required check per rung. A red check blocks the merge, and the merge queue only lets in what passed. Logs and evidence stay in your data centre.

A scenario names a rung, not a machine, so the same test runs on a laptop, in the lab and on the bench. A passing virtual result never counts as a hardware result. A plausible but wrong fix stays red: **closed-loop validation catches what code review alone misses.**

## The reference cockpit

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/reference-cockpit-dark.svg">
    <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/reference-cockpit.svg" alt="officina-showroom: X-Verse feeds the Android Automotive cluster and the radar ECU on QNX; the freshness gateway returns the warning level or radar unavailable">
  </picture>
</p>

**officina-showroom** is a sample mod that the factory builds and tests like any customer software. X-Verse drives the scenario. The radar fusion ECU runs on QNX, under the S-CORE launch and health managers. A freshness gateway marks the radar data stale when the sensor goes away, and the cluster on AOSP Display Safety shows "radar unavailable" instead of an old value. QNX draws nothing; it supervises and decides whether the data is still valid. The cluster keeps running when the infotainment VM hangs, and the safety functions keep running when the rich guest hangs.

The same cockpit runs fully virtual (Cuttlefish and QNX in QEMU) or with the QNX target on a real bench board. The showroom is a demonstration, not a certified safety product.

## What you get

| Capability | What it does |
|---|---|
| **Build and integration** | Bazel builds of S-CORE for Linux, QNX, AutoSD and EB corbos Linux targets, QNX images and hypervisor configurations, and Android Automotive builds with CTS/VTS. Shared remote cache and remote execution. Known-good module sets, docs-as-code and traceability gates |
| **Virtual ECUs** | S-CORE images, QNX in QEMU, the QNX Hypervisor with its guests, and multi-VM Cuttlefish, all as workloads on Kubernetes, for tests and for long-lived developer shells |
| **Simulation in the loop** | Hosting for X-Verse co-simulation with CARLA. Virtual ECUs plug into scenarios through Zenoh and Vector SIL Kit. Scenario runs, parameter sweeps and replay |
| **Hardware in the loop** | Test benches as leased cluster resources, with per-lease isolated bench networks, signed flashing, time sync, fault injection and CAN and SOME/IP gateways. The same release runs on virtual and physical ECUs |
| **Live run view** | Cluster, infotainment and the simulated world side by side, with the ECU state, timing and the verdict as the run happens, and replay afterwards |
| **Evidence by default** | Requirement → scenario → rung → result → artefacts, tool versions and bench identity, in write-once storage. One query answers "what proves this requirement?" Assessor-ready export |
| **Signed releases** | Every image and release is signed and ships with an SBOM and build provenance |
| **OEM ↔ Tier-1 collaboration** | Isolated tenants, signed supplier deliveries, and evidence exchange between separate installations. Supplier IP stays protected |
| **Developer experience** | GitHub as the front door, a CLI, a web portal, browser workspaces and devcontainers, consoles for virtual and physical ECUs, and AI-assisted failure review on a self-hosted model |
| **Extensible with mods** | Every capability is a mod. Add your own tools, toolchains and benches as private mods, without forking |

## Components

| Component | Role |
|---|---|
| `officina` | Command-line client: log in, submit, wait, logs, artefacts, scenarios, evidence |
| **officina-switchboard** | The API every job goes through: catalog, submit, logs, artefacts, role checks, speculative gating of merge candidates |
| **officina-lobby** | Web portal: tools, administration, one page per mod, the live run view |
| **officina-relay** | GitHub adapter: pull-request events in, checks and merge-queue results out |
| **officina-patchbay** | Enables and disables mods, resolves their dependencies, pins revisions |
| **officina-bootloader** | Deployer: plan, apply and destroy, including air-gapped installs from offline bundles |
| **officina-forge** · **forge-qnx** · **forge-aaos** | Build, integration, images, tests, gates and releases for S-CORE, QNX and Android Automotive |
| **officina-stash** | Bazel remote cache and remote execution |
| **officina-shells** | Virtual ECUs: S-CORE images, QNX in QEMU, the QNX Hypervisor, Cuttlefish |
| **officina-jack-in** | Plugs virtual and physical ECUs into a simulated scenario |
| **officina-bench** | Hardware-in-the-loop benches: inventory, leasing, flashing, time sync, bus gateways, fault injection |
| **officina-ledger** | Evidence index and write-once store |
| **officina-mirror** | Git, registry, package, AOSP and toolchain mirrors for offline sites |
| **officina-radar** | Metrics, logs, traces and dashboards |
| **officina-deck** · **officina-tty** · **officina-uplink** | Browser workspaces · consoles and flashing · gateway for AI agents and IDEs |
| **officina-showroom** | The reference cockpit sample |

## Security by design

The architecture was threat-modelled before the code, following ISO/SAE 21434 adapted to a development platform. What that means for you:

- Per-user identity end to end, a role check on every job, and no static keys.
- Virtual targets run unprivileged. Code from untrusted pull requests never reaches secrets, benches or shared caches.
- Build caches and remote-execution workers are separated by trust level, and releases are rebuilt without a cache.
- Every bench lease gets its own authenticated network with no route to the cluster, and only signed images are flashed.
- Rung, target and bench identity come from build provenance, not from what the job says about itself.
- Proprietary toolchains such as the QNX SDP stay inside your installation and are never sent to public CI.
- Every reused third-party component is pinned by digest and goes through a cooling-off period before an upgrade.

## One code base, four deployment profiles

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/deployment-profiles-dark.svg">
    <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/deployment-profiles.svg" alt="Deployment profiles: laptop, small lab, data centre and fleet">
  </picture>
</p>

Every script and test reads a target profile. Adding a site means adding a profile, not changing code. Capacity grows by adding nodes to a pool, benches to a site, or sites to a fleet.

## Principles

- **Open source.** Apache-2.0, the same licence as Eclipse S-CORE. Every shipped dependency has an OSI-approved licence.
- **On-premises first.** Runs where licences, test benches and safety evidence must stay, including fully air-gapped sites.
- **Open APIs, no lock-in.** Kubernetes, S3, OIDC, OCI and a Vault-compatible secrets API. No mandatory commercial component. Runs on any conformant Kubernetes.
- **One workflow engine.** Argo runs every job. GitHub only starts jobs and shows their results.
- **Security by design.** Per-user identity, role checks on every job, no static keys, signed images only, no secrets or benches for untrusted code.
- **Evidence by default.** Proof is a side effect of everyday development, not a separate project before an audit.
- **Closed-loop validation, tests first.** A safety-relevant change is accepted on a scenario verdict in simulation or on a bench, not on unit tests alone.
- **Reproducible.** Inputs are pinned by commit or digest, and every run records the exact revisions it used.

Officina SDV produces and keeps evidence for safety and cybersecurity work. It does not by itself make a product safe or compliant: the safety argument remains the integrator's responsibility.

Officina SDV reuses proven open-source projects instead of rewriting them: Kubernetes, Cilium, Rook-Ceph, Harbor, OpenBao, Keycloak, KubeVirt, Argo CD, Argo Workflows and Events, Kueue, Buildbarn, Cuttlefish, QEMU, Zenoh, Vector SIL Kit, Jumpstarter, Eclipse openDuT, sphinx-needs, Witness, OpenTelemetry, Prometheus, Thanos, Loki, Tempo and Grafana.

## Repositories

| Repository | Content |
|---|---|
| [officina-sdv](https://github.com/officina-sdv/officina-sdv) | The platform: core services, mods, deployer, docs |
| [.github](https://github.com/officina-sdv/.github) | This organisation profile, its diagrams and shared community files |

## Get involved

If your organisation builds on Eclipse S-CORE or X-Verse, Officina SDV lets you stop paying for the same factory twice. You can:
- **sponsor** the core team and the next milestones;
- **pilot** Officina SDV in your lab, as an OEM or a Tier-1;
- **contribute** engineers, mods, test benches or hardware;
- **join** the steering of the roadmap and governance.

Start a conversation in [GitHub Discussions](https://github.com/officina-sdv/officina-sdv/discussions). Report bugs in [Issues](https://github.com/officina-sdv/officina-sdv/issues). Report security vulnerabilities privately, as described in the repository's `SECURITY.md`.
