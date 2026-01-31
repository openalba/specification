# OpenALBA Specification v2.0

**Status**: Stable
**Version**: 2.0.0
**Last Updated**: 2026-01-31

This directory contains the OpenALBA specification version 2.0.

## Specification Sections

| File | Section | Title | Status |
|------|---------|-------|--------|
| [01-overview.md](01-overview.md) | 1 | Overview | Stable |
| [02-architecture.md](02-architecture.md) | 2 | Core Architecture | Stable |
| [03-baseline-methodology.md](03-baseline-methodology.md) | 3 | Baseline Methodology | Stable |
| [04-anomaly-scoring.md](04-anomaly-scoring.md) | 4 | Anomaly Scoring | Stable |
| [05-risk-scoring.md](05-risk-scoring.md) | 5 | Risk Scoring | Stable |
| [06-signal-definitions.md](06-signal-definitions.md) | 6 | Signal Definitions | Stable |
| [07-detection-patterns.md](07-detection-patterns.md) | 7 | Detection Patterns | Stable |
| [08-alerting.md](08-alerting.md) | 8 | Alerting Framework | Stable |
| [09-implementation.md](09-implementation.md) | 9 | Implementation Guide | Stable |

## Component Maturity

| Component | Status | Since | Notes |
|-----------|--------|-------|-------|
| Anomaly Score Calculation | Stable | v2.0 | Core scoring algorithm |
| Risk Score Calculation | Stable | v2.0 | Context-aware scoring |
| Statistical Baselines (Z-score, MAD, EWMA) | Stable | v2.0 | Foundation methods |
| ML Baselines (Isolation Forest) | Stable | v2.0 | Multivariate detection |
| ML Baselines (Autoencoder) | Experimental | v2.0 | Complex pattern learning |
| Cold Start Handling | Stable | v2.0 | Peer group fallbacks |
| Detection Patterns (15 patterns) | Stable | v2.0 | MITRE ATT&CK mapped |
| Alert Framework | Stable | v2.0 | Tier-based routing |
| Graph-based Entity Relationships | Draft | - | Planned for v2.1 |
| Federated Baseline Sharing | Draft | - | Under discussion |

## Reading Order

For new readers, we recommend reading the sections in order:

1. Start with **Section 1: Overview** to understand the purpose and scope
2. Review **Section 2: Core Architecture** for the system design
3. Study **Section 3: Baseline Methodology** for how "normal" is established
4. Learn **Section 4: Anomaly Scoring** for the core detection algorithm
5. Understand **Section 5: Risk Scoring** for contextual interpretation
6. Reference **Section 6: Signal Definitions** for OpenTelemetry mappings
7. Explore **Section 7: Detection Patterns** for specific threat detections
8. Configure **Section 8: Alerting Framework** for operational integration
9. Follow **Section 9: Implementation Guide** for deployment

## Conformance

Implementations claiming conformance to OpenALBA v2.0:

- **MUST** implement the anomaly score calculation as defined in Section 4
- **MUST** implement at least one baseline methodology from Section 3
- **SHOULD** implement risk score calculation as defined in Section 5
- **MAY** implement additional detection patterns beyond those specified

See [Section 1.3](01-overview.md#13-conformance-requirements) for full conformance requirements.

## Changelog

### v2.0.0 (2026-01-31)

- Initial stable release
- Dual-score architecture (anomaly + risk)
- 15 detection patterns with MITRE ATT&CK mapping
- OpenTelemetry native signal definitions
- Statistical and ML baseline methods

## Links

- **Full specification website**: [openalba.org/specification/v2.0](https://openalba.org/specification/v2.0)
- **Getting started guide**: [openalba.org/docs/getting-started](https://openalba.org/docs/getting-started)
- **Community**: [openalba.org/community](https://openalba.org/community)
