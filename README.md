# responsible-defi-skill

A Claude Code skill for the **trust and governance layer** of Solana DeFi protocol development.

> **Extends**: [solana-dev-skill](https://github.com/solana-foundation/solana-dev-skill)

---

## Why This Skill Exists

Every existing security skill in the Solana AI Kit covers **exploit prevention** — reentrancy, arithmetic overflow, signer validation. None cover the **trust layer**: the design decisions that determine whether users can trust a protocol's *intent*, not just its *correctness*.

This skill covers the gap:

```
┌─────────────────────────────────────────────────────────────────────┐
│              responsible-defi-skill (trust layer)                   │
│                                                                     │
│  ├── Admin Keys & Governance  (rug pull prevention)                 │
│  ├── Token Vesting            (team/investor lockup)                │
│  ├── Oracle Safety            (flash loan protection)               │
│  ├── MEV & Front-Running      (user protection)                     │
│  ├── Upgrade Authority        (audit integrity)                     │
│  ├── Liquidity Exit           (withdrawal guarantees)               │
│  └── On-Chain Transparency    (verifiable parameters)               │
│                        │                                            │
│                        ▼ references                                 │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  solana-dev-skill (exploit layer)                            │   │
│  │  ├── security.md        (program exploits)                   │   │
│  │  ├── programs-anchor.md (Anchor patterns)                    │   │
│  │  └── testing.md         (LiteSVM, Mollusk)                   │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## What's Covered

| Rug Vector | Skill File | Patterns |
|------------|-----------|----------|
| Admin drains liquidity unilaterally | [admin-governance.md](skill/admin-governance.md) | Squads multisig, 48h timelock, parameter bounds |
| Team dumps unlocked tokens on TGE | [token-vesting.md](skill/token-vesting.md) | VestingAccount, cliff/linear, revoke patterns |
| Flash loan manipulates oracle price | [oracle-safety.md](skill/oracle-safety.md) | Pyth V2, Switchboard, circuit breaker, dual-oracle |
| Users sandwiched on every swap | [mev-frontrunning.md](skill/mev-frontrunning.md) | min_amount_out, commit-reveal, deadline |
| Deployer replaces audited program | [upgrade-authority.md](skill/upgrade-authority.md) | Freeze, Squads transfer, DAO governance |
| Users paused while team exits | [liquidity-exit.md](skill/liquidity-exit.md) | Bounded fees, symmetric pause, permissionless |
| Fee recipient changed silently | [transparency.md](skill/transparency.md) | ProtocolConfig PDA, events, README template |

---

## Installation

### Recommended: Custom Install

```bash
git clone https://github.com/SamuelOluwayomi/responsible-defi-skill
cd responsible-defi-skill
./install-custom.sh
```

The custom installer:
- Detects if you already have `solana-dev-skill` and skips reinstalling it
- Lets you choose install location (`~/.claude/skills/` or `./.claude/skills/`)
- Lets you choose where to place `CLAUDE.md`

### Standard Install (CI/Automation)

```bash
./install.sh        # Interactive with defaults
./install.sh -y     # Non-interactive, all defaults
```

**Standard defaults:**
- Location: `~/.claude/skills/`
- Installs both `solana-dev` and `responsible-defi` skills
- Copies `CLAUDE.md` to `~/.claude/`

### One-liner (curl)

```bash
curl -fsSL https://raw.githubusercontent.com/SamuelOluwayomi/responsible-defi-skill/main/install.sh | bash
```

---

## Default Stack (2026)

| Layer | Choice |
|-------|--------|
| Programs | Anchor 0.31+ |
| Multisig | Squads v4 |
| Oracle (primary) | Pyth V2 (`pyth_solana_receiver_sdk`) |
| Oracle (secondary) | Switchboard v3 |
| Testing | LiteSVM, Mollusk |
| Frontend | @solana/kit + @solana/react-hooks |

---

## Usage

### Run a Full Pre-Launch Trust Audit

```
/defi-review
```

Produces: findings report (🔴 Critical / 🟡 High / 🟢 Pass / ⬜ N/A) + checklist completion % + READY/NOT READY verdict.

### Targeted Scope Review

```
/defi-review --scope oracle     # Oracle safety only
/defi-review --scope admin      # Admin governance only
/defi-review --scope token      # Vesting only
```

### Ask Claude Directly

```
"Check my admin key setup for rug pull vectors"
"Is this oracle integration safe for a lending protocol?"
"What vesting schedule should team tokens use?"
"Review my pause mechanism for asymmetric access"
"How do I freeze my program upgrade authority before launch?"
```

---

## Trust Stack

```
Most Trusted                                              Least Trusted
─────────────────────────────────────────────────────────────────────
  Frozen program  →  DAO + timelock  →  Multisig  →  Single EOA
  On-chain bounds →  On-chain config →  Docs      →  Goodwill
```

> Trustworthy DeFi is not about intent — it is about constraints.
> A protocol that *could* rug users will be treated as one that *will*.

---

## Repository Structure

```
responsible-defi-skill/
├── CLAUDE.md
├── README.md
├── LICENSE
├── install.sh
├── install-custom.sh
│
├── skill/
│   ├── SKILL.md               ← lean routing hub
│   ├── admin-governance.md
│   ├── token-vesting.md
│   ├── oracle-safety.md
│   ├── mev-frontrunning.md
│   ├── upgrade-authority.md
│   ├── liquidity-exit.md
│   └── transparency.md
│
├── agents/
│   └── defi-reviewer.md       ← trust audit agent
│
├── commands/
│   └── defi-review.md         ← /defi-review command
│
└── rules/
    └── rust.md                ← auto-loaded DeFi coding rules
```

---

## Related Skills

| Skill | Layer | Relationship |
|-------|-------|--------------|
| [solana-dev-skill](https://github.com/solana-foundation/solana-dev-skill) | Exploit prevention | Required dependency |
| solana-auditor-skill | Audit lifecycle | Complementary |
| responsible-defi-skill | **Trust/governance** | This skill |

---

## License

MIT — see [LICENSE](LICENSE)

---

Maintained by [SamuelOluwayomi](https://github.com/SamuelOluwayomi) · Submitted to [Superteam Brasil Bounty](https://superteam.fun/earn/listing/skills)
