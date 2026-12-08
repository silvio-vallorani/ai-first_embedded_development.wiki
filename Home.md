# AI-First Embedded Development

This Wiki is generated automatically from the Markdown sources in the main repository.
Edit the source documents in the main repository; do not edit generated Wiki pages directly.

## Project

- [AI-First Embedded Development Template](Project-Overview)
- [AI-First Embedded Development](Documentation-Index)

## Architecture

- [Architecture overview](System-Architecture)
- [QSPI NOR memory map (initial proposal)](Memory-Architecture)
- [Boot flow](Boot-and-Recovery)
- [Firmware update and paired slot swap](Firmware-Update)
- [Architecture Decision Records](Architecture-Decisions)
- [GitHub Wiki Publishing](WIKI-PUBLISHING)

## Build and quality

- [MCUXpresso SDK setup](Build-System-MCUXpresso-SDK)
- [Unit testing strategy](Testing-and-Validation)

## Examples

- [Dual-core LED toggle (AIF254-4 / MIMXRT1180-EVK, MIMXRT1189)](Example-Dual-Core-LED-Toggle)

## Architecture Decision Records

- [ADR-0001: Multi-board architecture](ADR-0001-multi-board)
- [ADR-0002: RTOS-independent architecture](ADR-0002-rtos-independent)
- [ADR-0003: CM33-first dual-core boot](ADR-0003-m33-first-boot)
- [ADR-0004: QSPI NOR memory architecture](ADR-0004-qspi-memory)
- [ADR-0005: CM7 TCM-first execution](ADR-0005-cm7-tcm-first)
- [ADR-0006: Atomic dual-core firmware update](ADR-0006-atomic-dual-core-update)
- [ADR-0007: Immutable recovery and redundant MCUboot](ADR-0007-recovery-and-redundant-mcuboot)
- [ADR-0008: Release and debug version policy](ADR-0008-version-policy)
- [ADR-0009: Factory data protection](ADR-0009-factory-data)
- [ADR-0010: NXP SDK and build system](ADR-0010-sdk-and-build)
- [ADR-0011: Security, CRA and SBOM](ADR-0011-security-cra-sbom)
- [ADR-0012: Documentation and AI workflow](ADR-0012-documentation-ai-workflow)
- [ADR-0013: Slot swap and 50-percent sector reserve](ADR-0013-slot-swap-and-sector-reserve)
- [ADR-0014: MCUboot integration, phase 1 (NXP reference layout)](ADR-0014-mcuboot-phase1-nxp-layout)
- [ADR-0015: Logging service and persistent log region](ADR-0015-logging-and-persistent-log-region)
- [ADR-0016: Security architecture, phase 2 (layout, TrustZone, encryption, keys, debug)](ADR-0016-security-architecture-phase2)
- [ADR-0017: SEGGER J-Link as the reference SWD probe](ADR-0017-reference-debug-probe-jlink)
