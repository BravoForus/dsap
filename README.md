# DSAP: Digital Sovereign Assessment Platform

DSAP is an open-source platform and control library for assessing whether a cooperative genuinely holds the rights, skills and practical control to run its own digital systems. It checks evidence instead of trusting a provider's promises.

Owner: [FORUS Digital Cooperative](https://forus.digital). Author: Chris Prinsloo (see [AUTHORS.md](AUTHORS.md)).

## Status

Early stage. This repository holds the platform specification and a draft machine-readable control library (v0.1-draft). The application code is not yet built. Everything here is a draft and open to review.

## What it assesses

The methodology tests four things:

1. **Ownership and rights:** does the cooperative hold legal title, or enforceable licence rights, over the systems it depends on?
2. **Local control:** can the cooperative's own people operate, change and administer the systems?
3. **Data:** does the cooperative control, and can it export, its own data?
4. **Exit and continuity:** can the cooperative leave a provider or survive an outage without losing its operations?

A high score alone never equals sovereignty. Critical gate failures block an unconditional recommendation.

## Contents

- `platform-specification-v1.0.md`: architecture, roles, assessment gates, evidence model and build brief.
- `seed-controls-v0.1-draft.json`: methodology, gates, domains and seed controls in machine-readable form.
- `AUTHORS.md`: author and owner.

## Sustainable Development Goals

Relevant to SDG 8 (decent work and economic growth), SDG 9 (industry, innovation and infrastructure), SDG 10 (reduced inequalities) and SDG 17 (partnerships), by helping cooperatives keep ownership and control of the digital tools their members depend on.

## Licence and ownership

Code and documentation in this repository are licensed under the [Apache License 2.0](LICENSE). FORUS Digital Cooperative owns DSAP and holds the copyright. It owns the DSAP name, the FORUS certification mark and the methodology it contributes. The licence covers use of this repository's contents. It does not grant the right to issue certificates under the FORUS name or mark.

## Open standards, data and privacy

- Assessment data must be exportable in open formats (JSON and CSV) at any time.
- Cooperative and learner evidence is private by default and role-based.
- Personal data handling follows the data protection law that applies where the assessed cooperative operates (for example POPIA in South Africa and GDPR where applicable).
- The platform is intended to be hosted on any standard infrastructure with no dependency on a single provider.

## Do no harm

DSAP assesses organisations, not individuals. Assessments need the cooperative's consent, results are reviewed by a human before any certification recommendation, and appeals and complaints routes are part of the scheme design.

## Contributing

Issues and pull requests are welcome. Please open an issue first for larger changes. Methodology changes are reviewed by the FORUS-chaired scheme committee.

## Contact

FORUS Digital Cooperative, https://forus.digital
