# Localisation

Localisation produces, checks, reviews and reuses translations of content that another artefact owns. Human translation works with no machine engine, and only the source owner adopts and publishes a translation.

This repository contains the public contract and declarations only, without implementation or release.

## Capabilities

- Translation requests, batches, assignment and human translation
- Risk tiers, structural checks and qualified review
- Terminology, translation memory and reader feedback
- Handoff to the source owner, with coverage and usage queries
- Optional machine translation through an approved engine
- Optional workspace and reader controls; the service works headless

It does not render interface messages, switch language, format values or route by locale, and a multilingual host does not need it for those.

## Installation requirements

- Node.js and PostgreSQL versions as stated in the [contract](CONTRACT.md#install)
- A `pg`-compatible pool with separate migration and runtime roles
- Trusted caller resolution and access decisions, effective settings, encryption of protected text, and a source-owner binding for each content owner

## Integration

A host composes the service with one call, mounts the optional HTTP handler, and runs its tasks and event relay. [CONTRACT.md](CONTRACT.md#composition) shows the call; do not copy it from elsewhere.

## Dependencies

Required: transactional PostgreSQL, IAM caller resolution and access decisions, Configuration, Clock, UUID Generator, Cryptographic and Error Normalisation. Providers for machine translation, qualified review, policy constraints, safety, procedures, independent evidence, transport, caching and presentation are needed only for the mode that uses them. See [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json).

## Documents

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | The complete public contract and open reconciliations |
| [RESOURCES.md](RESOURCES.md) | The design, governing rules and technical references |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted development |
| [toolchain.json](toolchain.json) | Development versions |
