<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# OSPFv2 and OSPFv3 link-state routing

A router needs to distinguish an invalid Hello from a valid Hello that belongs to another area.

**Planning stage.** This repository describes a proposed library for [Qedran](https://github.com/glebvmx/rattler). It has no executable, checked protocol proofs or release.

[Design](DESIGN.md) · [Roadmap](ROADMAP.md) · [Proof goals](PROOFS.md) · [RFC scope](docs/RFC.md) · [Next task](HANDOFF.md)

## First acceptance case

A 24-byte header and 20-byte Hello body admit zero neighbors. Adding a 4-byte router ID changes the declared length to 48. Reject a partial ID. Check that a valid Hello from the wrong area leaves the neighbor table unchanged.

## Qedran

**Designed for AI. Verified by mathematics.**

AnTT checks individual properties against explicit models and assumptions. The language's positioning makes no claim of full compiler correctness or verification of this design.

[Apache-2.0](LICENSE) · [Brand guide](https://github.com/glebvmx/rattler/blob/main/BRAND.md)
