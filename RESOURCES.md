# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

## Governing architecture

Normative.

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Document hierarchy | Which document wins | [README.md](https://github.com/nuxt-layers/architecture/blob/master/README.md) |
| Localisation design | Approved responsibilities, behaviour and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/localisation/capability-record.md) |
| Localisation descriptor | Interfaces and conceptual dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/localisation/artefact.json) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [schemas](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Capability standard | Capability ownership, declarations and export | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Engineering standard | Layout, test specification and quality | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Composition standard | Assembly, validation and lifecycle | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Security standard | Security controls | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Personal data | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and access standard | Callers, authority and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Presentation standard | Optional screens and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Composition-Supplied Persistence and Capability-Owned Schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Polyglot Persistence and Data-Store Security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Continuous Development and Layer Integration | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless Capability Layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation Style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Trivial Composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Development Toolchain Baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant Hierarchy and Accountable Digital Control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy Authority, Governance and Commercial Entitlements | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Outcome-directed machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Infrastructure architecture | Provisioned environments and resource contracts | [infrastructure](https://github.com/nuxt-layers/infrastructure) |

## Provider contracts

Normative for the interfaces consumed. Where an entry does not yet offer a compatible interface, see *Open reconciliation* in the contract.

| Entry | Used for | Reference |
|---|---|---|
| IAM Integration contract | Caller resolution and access decisions | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| Configuration contract | Effective settings and setting changes | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Clock contract | Current time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator contract | Record identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic contract | Content digests and protection | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error projection | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Integrations contract | Remote provider operations | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Privacy contract | Disclosure and retention constraints | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Qualified legal constraints | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Audit contract | Independent evidence | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Message Queue contract | Event transport | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Scheduler contract | Task triggering | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Caching contract | Derived cache | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| Theme Manager contract | Presentation theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Publisher contract | Source owner of documents | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Technical specifications

| Entry | Status | Used for | Reference |
|---|---|---|---|
| BCP 47 | Normative | Language tags and lookup | [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646), [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647) |
| Unicode locale data | Normative | Locale data, plural rules | [UTS #35](https://www.unicode.org/reports/tr35/) |
| ECMAScript Internationalisation | Normative | Formatting semantics | [ECMA-402](https://tc39.es/ecma402/) |
| ICU MessageFormat | Normative | Interface message arguments | [Formatting messages](https://unicode-org.github.io/icu/userguide/format_parse/messages/) |
| XLIFF 2.1 | Normative | Structured interchange | [OASIS XLIFF 2.1](https://docs.oasis-open.org/xliff/xliff-core/v2.1/xliff-core-v2.1.html) |
| Canonical JSON | Normative | Digest input | [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) |
| SHA-256 | Normative | Digests | [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| Problem details | Normative | HTTP errors | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |
| CSV | Normative | Tabular export | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) |
| WCAG 2.2 | Normative | Presentation accessibility, level AA | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS | Normative | Security verification baseline | [ASVS](https://owasp.org/www-project-application-security-verification-standard/) |
| ITS 2.0 | Informative | Structured language annotation | [W3C ITS 2.0](https://www.w3.org/TR/its20/) |
| Translation services | Informative | Human translation, where applicable | ISO 17100:2015 |
| Post-editing | Informative | Machine output post-editing, where applicable | ISO 18587:2017 |
| Translation evaluation | Informative | Quality evaluation, where applicable | ISO 5060:2024 |
| Nuxt | Informative | Optional presentation layer | [Nuxt layers](https://nuxt.com/docs/getting-started/layers) |

These references establish no certification or legal compliance.
