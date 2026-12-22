#  Generalised DePIN Protocol: A Framework for Decentralized Physical Infrastructure Networks 

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-blue)](LICENSE)

Author: [Dipankar Sarkar](https://www.dipankar.name/)

This paper introduces the Generalised DePIN (GDP) protocol, a comprehensive framework for decentralized physical infrastructure networks. GDP establishes a modular system, enabling tailored application across sectors like ridesharing and power systems. Leveraging device onboarding, multi-sensor redundancy, and a reward/penalty mechanism, GDP promotes genuine behavior and ensures network-wide vigilance. Through continuous audits and updates, the protocol remains dynamic, ensuring sustainable decentralized operations.

Arxiv: https://arxiv.org/abs/2311.00551

PDF: https://arxiv.org/pdf/2311.00551.pdf

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

The paper text and figures are licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International).
The conference style file `neurips_2021.sty` is third-party and keeps its own terms.
