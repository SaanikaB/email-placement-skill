# email-placement

A [Claude Code](https://claude.ai/claude-code) skill that scores the probability of an HTML email landing in Gmail's **Promotions tab** vs **Primary inbox**.

## What it does

Paste in any HTML email and get back:

- **Score** across 18 deliverability signals (UTM params, unsubscribe links, image count, CTA buttons, ESP frameworks, and more)
- **Placement prediction** — 🟢 Likely Primary / 🟡 Borderline / 🔴 Very likely Promotions
- **Top 3 factors** pushing the email toward Promotions
- **Top 3 actionable fixes** with specific recommendations
- **What's working in your favor**

## Install

```bash
git clone https://github.com/SaanikaB/email-placement-skill \
  ~/.claude/skills/email-placement
```

## Usage

In any Claude Code session, run:

```
/email-placement
```

Then paste in your HTML email (or provide a file path).

## Signals scored

| Category | Examples |
|----------|---------|
| **Strong (3 pts)** | Unsubscribe link, UTM parameters, MJML/ESP framework, 3+ CTA buttons, event/webinar section |
| **Medium (2 pts)** | 4+ images, 3+ content sections, company logo, footer with address + social icons, preheader text, merge tags, Google Fonts |
| **Weak (1 pt)** | Nested table layout, promotional language, image-linked CTAs |

**Score interpretation:**
- 0–10 → 🟢 Likely Primary
- 11–18 → 🟡 Borderline
- 19+ → 🔴 Very likely Promotions

## Background

Built from analysis of real Intercom newsletter emails — comparing an identical send where one landed in Promotions and one in Primary. The scoring model reflects the signals Gmail's classifier weighs most heavily.
