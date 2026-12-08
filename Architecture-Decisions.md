# Architecture Decision Records

Statuses: Proposed, Accepted, Deprecated, Superseded. Accepted means the architectural direction is agreed; it does not imply hardware validation. Update ADRs in the same change as implementation.

| ADR | Decision | Status |
|---|---|---|
| [0001](ADR-0001-multi-board) | Multi-board architecture | Accepted |
| [0002](ADR-0002-rtos-independent) | RTOS-independent architecture | Accepted |
| [0003](ADR-0003-m33-first-boot) | CM33-first dual-core boot | Accepted; validation pending |
| [0004](ADR-0004-qspi-memory) | QSPI NOR memory architecture | Accepted; map is initial |
| [0005](ADR-0005-cm7-tcm-first) | CM7 TCM-first execution | Proposed |
| [0006](ADR-0006-atomic-dual-core-update) | Atomic dual-core update | Accepted requirement |
| [0007](ADR-0007-recovery-and-redundant-mcuboot) | Immutable recovery + redundant MCUboot | Accepted target; ROM support assumed |
| [0008](ADR-0008-version-policy) | Upgrade/downgrade policy | Accepted |
| [0009](ADR-0009-factory-data) | Factory data protection | Proposed |
| [0010](ADR-0010-sdk-and-build) | SDK and build system | Accepted |
| [0011](ADR-0011-security-cra-sbom) | Security, CRA and SBOM | Accepted |
| [0012](ADR-0012-documentation-ai-workflow) | Documentation and AI workflow | Accepted |
| [0013](ADR-0013-slot-swap-and-sector-reserve) | Slot swap and 50% sector reserve | Accepted direction; implementation pending |
| [0014](ADR-0014-mcuboot-phase1-nxp-layout) | MCUboot phase 1 with NXP reference layout | Accepted for phase 1; validation pending |
| [0015](ADR-0015-logging-and-persistent-log-region) | Logging service and persistent log region | Accepted; validation pending |
| [0016](ADR-0016-security-architecture-phase2) | Security architecture phase 2: layout, TrustZone, encryption, keys, debug | Proposed (draft); AIF254-4 spikes pending |
| [0017](ADR-0017-reference-debug-probe-jlink) | SEGGER J-Link as the reference SWD probe | Accepted; hardware validation pending |
