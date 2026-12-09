# vibe-vault

A small SOL vault in Anchor, the kind an AI writes on a first pass.

Part of "Solana for Vibe Coders #2: The Bugs Your AI Writes" (Superteam Thailand).

## What it does
- `initialize` creates a state account and a vault PDA for one owner.
- `deposit` moves SOL from the owner into the vault.
- `withdraw` moves SOL out of the vault, signed by the vault PDA with its seeds.

## Your job
Read `programs/vault/src/lib.rs`, find the bug, describe how an attacker would
abuse it, and write the smallest fix.

## Build

    anchor keys sync
    anchor build

Anchor 1.2.2.
