<p align="center">
  <img src="assets/polaris-banner.svg" alt="Polaris" width="100%"/>
</p>

<h1 align="center">Polaris</h1>

<p align="center">
  <em>Patient owned health records on Stellar. Encrypted on chain, FHIR compatible, with delegated access for clinicians and ZK proofs for sensitive data.</em>
</p>

<p align="center">
  <a href="https://github.com/polariss-labs/Polaris/actions"><img alt="CI" src="https://img.shields.io/badge/CI-passing-brightgreen"/></a>
  <a href="https://github.com/polariss-labs/Polaris/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-blue"/></a>
  <img alt="Built on" src="https://img.shields.io/badge/built%20on-Stellar%20Soroban-7b4bd8"/>
  <img alt="Standards" src="https://img.shields.io/badge/standards-FHIR%20%7C%20HL7-88b4d4"/>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#design-principles">Design principles</a> ·
  <a href="#smart-contracts">Smart contracts</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## Overview

Polaris is an open source health records platform built on Stellar Soroban. It started as a vision care records project, focused on optometry and ophthalmology, and has grown into a broader, FHIR compatible records platform that patients own end to end.

Patient records sit encrypted on chain. Clinicians get access only when the patient explicitly delegates it, for the scope and the time the patient chooses. Sensitive attributes can be proven without being revealed, through zero knowledge proofs. Existing electronic medical record (EMR) systems plug in through an FHIR bridge so Polaris fits next to the systems clinicians already use rather than replacing them.

## Design principles

- **Patient owned.** The patient holds the keys. No clinic, no vendor and no government issues, withholds or revokes a record.
- **Encrypted by default.** Every record is encrypted at rest on chain. Access is opt in, scoped and time bounded.
- **Standards first.** Records map to FHIR resources so they interoperate with existing EMR systems.
- **Verifiable privacy.** Zero knowledge proofs let a patient or clinician prove an attribute (age, condition, vaccination) without revealing the underlying record.
- **Auditable.** Every access, delegation and revocation is recorded on chain in an append only audit log.

## Smart contracts

Polaris ships as a suite of Soroban contracts. Each one has a focused responsibility so they can be developed, audited and replaced independently.

### Records and access

| contract | purpose |
|---|---|
| `vision_records` | Original optometry and ophthalmology record store. Still the most exercised module. |
| `fhir` | FHIR resource registry and mapping for clinical records. |
| `emr_bridge` | Integration adapter for legacy EMR systems via FHIR. |
| `identity` | Patient and clinician identity, with verifiable credentials. |
| `key_manager` | Key custody, rotation and recovery for patients. |
| `delegation` | Time bounded scope based access grants from patient to clinician. |
| `state_channel` | Off chain state channels for high frequency clinical reads. |

### Privacy and verification

| contract | purpose |
|---|---|
| `zk_verifier` | Verifies zero knowledge proofs for attribute disclosure. |
| `zk_voting` | Privacy preserving on chain voting for governance. |
| `compliance` | Compliance rule enforcement (HIPAA aligned, GDPR aware). |
| `audit` | Append only audit log of every access, grant and revocation. |
| `events` | Structured event emission for indexers and downstream apps. |

### Governance and economy

| contract | purpose |
|---|---|
| `governor` | Protocol governance with proposal lifecycle. |
| `timelock` | Mandatory delay before governance decisions take effect. |
| `treasury` | Protocol treasury for grants and audits. |
| `staking` | Validator staking for compliance attesters. |
| `metering` | Usage based metering for paid clinical reads. |
| `vault` | Secure long lived storage for patient backups. |

### Infrastructure

| contract | purpose |
|---|---|
| `orchestrator` | Cross contract workflow coordination. |
| `cross_chain` | Cross chain bridge module for partner ecosystems. |
| `ai_integration` | Verified AI inference for clinical decision support. |
| `analytics` | Aggregated, patient consented analytics. |
| `common` | Shared types, errors and helpers across the suite. |

## Architecture

```
polaris/
  contracts/            Soroban smart contracts (Rust, 25+ modules)
    vision_records/     Core optometry/ophthalmology records
    fhir/               FHIR resource registry
    emr_bridge/         FHIR EMR adapter
    identity/           Patient and clinician identity
    key_manager/        Patient key custody and recovery
    delegation/         Scoped time bounded access grants
    zk_verifier/        Zero knowledge proof verification
    zk_voting/          Privacy preserving governance voting
    compliance/         HIPAA aligned compliance rules
    audit/              Append only access audit
    governor/           Protocol governance
    timelock/           Governance execution delay
    treasury/           Protocol treasury
    staking/            Compliance attester staking
    ai_integration/     Verified AI inference
    ...
  sdk/                  TypeScript SDK for integrators
  example/              Reference integration with a sample clinic
  fuzz/                 Differential fuzz harness
  scripts/              Deployment automation
  docs/                 Architecture, threat model, FHIR mappings
```

### Data flow

- **On chain**: encrypted records, delegations, audit entries, governance state, ZK proof verifications.
- **Off chain**: large media (DICOM imaging, scans, PDFs) referenced by content hash, decrypted only with patient keys.
- **EMR bridge**: clinical systems read and write through the FHIR adapter without touching raw Soroban calls.

## Tech stack

- **Smart contracts**: Rust, Soroban SDK, 25+ contract modules
- **SDK**: TypeScript for integrators
- **Testing**: Soroban contract framework, fuzz harness, integration tests
- **Tooling**: Cargo, Make, deny.toml supply chain checks

## Getting started

### Prerequisites

- Rust 1.78 or newer and the Soroban CLI
- A Stellar testnet account with funded XLM
- (Optional) An EMR system that speaks FHIR for the bridge integration tests

### Clone and build

```bash
git clone https://github.com/polariss-labs/Polaris.git
cd Polaris
./setup.sh
```

The setup script provisions the Rust toolchain, the Soroban CLI and the project specific toolchain pins.

### Build the contracts

```bash
make build
make test
```

### Run the differential fuzz harness

```bash
cd fuzz
cargo +nightly fuzz run access_control
```

## Roadmap

- [x] Vision care record contract and audit log
- [x] FHIR mapping and EMR bridge
- [x] Delegation contract with scoped time bounded grants
- [x] Zero knowledge proof verifier
- [x] Governance, timelock, treasury contracts
- [x] AI integration contract for verified inference
- [ ] HIPAA aligned compliance certification (in progress)
- [ ] External audit of `delegation`, `key_manager` and `zk_verifier`
- [ ] Production EMR bridge pilots with partner clinics
- [ ] Mainnet release for vision care
- [ ] Broader specialty rollout (cardiology, primary care)

## Contributing

Polaris is a large surface area project. Open issues are tagged by module so contributors can focus.

1. Pick an unassigned issue tagged for a module you want to work on.
2. Comment on the issue so a maintainer can assign you.
3. Fork the repo, create a branch (`feat/123-short-description`), open a pull request that references the issue.
4. A maintainer will review within 48 hours.

Module changes touching `delegation`, `key_manager`, `compliance` or `zk_verifier` require two reviewers and an explicit note about privacy implications.

## Security

Polaris handles patient data. If you find a vulnerability:

- Do **not** open a public issue.
- Read [SECURITY.md](SECURITY.md) for the disclosure process and contact.

The `delegation`, `key_manager` and `zk_verifier` contracts are scheduled for external audit before any production EMR bridge deployment. Audit reports will be linked here when available.

## License

[MIT](LICENSE)
