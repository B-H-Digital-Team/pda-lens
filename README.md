# pda-lens

A small static analyzer for Solana Anchor programs.

## What it checks

- **PDA seed collisions** — seeds that can be supplied from user input and collide with another account's derivation.
- **Signer / owner checks** — `AccountInfo` fields that are read or written without `is_signer` or owner verification.
- **Cross-program CPI authority** — CPI calls whose signer seeds or target program are derived from unvalidated accounts.

## Status

Early prototype (Holm Research). Runs as a CLI inside a larger audit pipeline:
LSP-free Rust parser -> rule pass -> JSON findings -> triage.

## Usage

```
pda-lens scan ./programs
```
