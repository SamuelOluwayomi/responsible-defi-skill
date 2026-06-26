---
name: responsible-defi
description: Trust and governance layer for DeFi protocol development on Solana. Covers rug pull prevention, token vesting, oracle safety, MEV/front-running protection, upgrade authority, liquidity exit guarantees, and on-chain transparency. Extends solana-dev-skill (exploit prevention) and complements solana-auditor-skill (audit lifecycle). Use when building or reviewing any Solana DeFi protocol for pre-launch trust readiness.
user-invocable: true
extends: solana-dev-skill
---

# Responsible DeFi Skill

> Trustworthy DeFi is not about intent — it is about constraints.
> A protocol that *could* rug users will be treated as one that *will*.

This skill covers the **trust and ethics layer** of DeFi protocol development on Solana — the patterns that protect users, build verifiable trust, and prevent common rug vectors.

- Complements `solana-dev-skill/security.md` (program-level exploit prevention)
- Complements `solana-auditor-skill` (audit process and lifecycle)
- Covers: trust design, governance, vesting, oracle hygiene, MEV disclosure, upgrade authority, withdrawal guarantees

---

## When to Load Which File

| Task | Load |
|------|------|
| Setting up admin keys, multisig, timelocks | [admin-governance.md](admin-governance.md) |
| Vesting team/investor token allocations | [token-vesting.md](token-vesting.md) |
| Integrating price oracles safely | [oracle-safety.md](oracle-safety.md) |
| Slippage protection, MEV, front-running | [mev-frontrunning.md](mev-frontrunning.md) |
| Program upgrade authority and immutability | [upgrade-authority.md](upgrade-authority.md) |
| Withdrawal guarantees, pause mechanics | [liquidity-exit.md](liquidity-exit.md) |
| On-chain config, events, disclosure | [transparency.md](transparency.md) |
| Full pre-launch checklist | Load all files above |

---

## Core Principle

Every privileged action you leave accessible, every undisclosed upgrade path, and every unvetted oracle is a liability your users are silently absorbing. Responsible DeFi converts trust assumptions into on-chain guarantees.

```
Trust Stack (bottom = strongest guarantee)
─────────────────────────────────────────
  Docs / Off-chain promises      ← weakest
  Multisig keys
  Timelocked multisig
  DAO governance + timelock
  Frozen / immutable program     ← strongest
```

---

## Quick Reference: What Kills Protocols

| Vector | Mitigation File |
|--------|----------------|
| Admin drains liquidity unilaterally | [admin-governance.md](admin-governance.md) |
| Team dumps unlocked tokens on TGE | [token-vesting.md](token-vesting.md) |
| Flash loan manipulates oracle price | [oracle-safety.md](oracle-safety.md) |
| Users sandwiched on every swap | [mev-frontrunning.md](mev-frontrunning.md) |
| Deployer replaces audited program | [upgrade-authority.md](upgrade-authority.md) |
| Users paused while team exits | [liquidity-exit.md](liquidity-exit.md) |
| Fee recipient changed silently | [transparency.md](transparency.md) |

---

## Agents & Commands

- Use `/defi-review` command to run a full responsible DeFi audit on a protocol
- Use `defi-reviewer` agent for architecture review sessions
