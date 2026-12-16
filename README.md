# Ecom Agent Skills

Free AI agent skills for ecommerce operators. Ten money jobs, not
162 prompts. Each skill is a proper `SKILL.md` in the Agent Skills
format (YAML frontmatter with trigger description, workflow, output
template, worked example, guardrails, quality checklist) — drop a
folder into Claude Code, Cursor, or paste it into any AI chat.
No API keys, no scripts, no lock-in, MIT.

## Install

```bash
git clone https://github.com/MintCodes/ecom-agent-skills
cp -r ecom-agent-skills/skills/pdp-conversion-audit ~/.claude/skills/
```

Or copy any single skill folder to `~/.claude/skills/` (all
projects) or `.claude/skills/` (one project). The agent loads a
skill when your request matches its description.

## Skills

| Skill | Job |
|---|---|
| [pdp-conversion-audit](skills/pdp-conversion-audit/SKILL.md) | Audit a product page like a sceptical buyer, ranked paste-ready fixes |
| [product-descriptions-seo](skills/product-descriptions-seo/SKILL.md) | Descriptions that rank and sell, no keyword stuffing, no invented claims |
| [ugc-ad-scripts](skills/ugc-ad-scripts/SKILL.md) | 10-30 honest UGC hooks/scripts per concept, creator brief included |
| [cart-recovery-flows](skills/cart-recovery-flows/SKILL.md) | Abandoned-cart email/SMS flows, objection per message, honest incentives |
| [support-replies](skills/support-replies/SKILL.md) | Support replies and macros in your voice, human approves every send |
| [competitor-monitor](skills/competitor-monitor/SKILL.md) | Dated competitor pricing/offers/positioning, change log, response options |
| [review-mining](skills/review-mining/SKILL.md) | Reviews into objections, defect patterns, PDP fixes and ad angles |
| [brand-impersonation-check](skills/brand-impersonation-check/SKILL.md) | Find fake stores/lookalike domains impersonating your brand |
| [fake-store-takedown-evidence](skills/fake-store-takedown-evidence/SKILL.md) | Registrar/host/processor takedown evidence packs that get scam shops removed |
| [chargeback-dispute-evidence](skills/chargeback-dispute-evidence/SKILL.md) | Chargeback evidence packs by reason code, timeline, exhibits, response letter |

The last two are the niche ones most packs skip: detection is easy,
the paperwork that removes a fake store or wins a dispute is not.

## How each skill is built

- Frontmatter `description` carries the trigger phrases, so the
  agent picks the right skill from a plain-language request
- When to use / inputs needed / ask-first intake template
- Step-by-step workflow and an exact output format
- Worked example, always labelled synthetic
- Guardrails and a quality checklist the agent checks before answering
- Edge cases and handoffs to sibling skills

## Rules

- Human approves everything before it sends/publishes
- No invented reviews, counts, discounts or customer claims
- AI presenters never claim to be customers
- Label synthetic examples as synthetic; date every external fact

Built by Justin Vaitkus (@mintvait). I also build
[Impostro](https://impostro.com) — lookalike-domain monitoring.
Check your brand free: https://impostro.com/lookalike-domain-checker

New skills + products in my newsletter first.
